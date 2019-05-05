# InvocationAdvice
An invocation advice corresponds to the middelware in an Asp.Net Core application. An advice can be registered by specifying a cutpoint(labda) that selects which method that the advice applies to.

## Invocation Scopes and settings
The five invocation scopes are:
* Global
* Assembly
* Interface
* Method
* Runtime

Only the Global->Method scopes can be configured programatically. Once the application has started the runtime scope may be used to cache settings provided in any of the lower scopes or instances resolved by the IoC container.

When an advice evaluates it can search for settings in the different scopes. Starting from the Runtime scope and moving up through the Method, Interface, Assembly and then finally the global scope.

The advices (or middlewares) are registered as an ordered list for each method definition. The order that they are added is the same order that they are evaluated.

The following picture illustrates how the handlers are invoked:

![solidproxy-invocationadvice.png](solidproxy-invocationadvice.png)

The container to the left is an ordinary container without any aspects applied. The one to the right has been configured by doing:

    serviceCollection.AddSolidProxyAdvice(typeof(InvocatiionAdvice1<,,>), true);
    serviceCollection.ConfigureInterface<InterfaceY>().AddSolidProxyAdvice(typeof(InvocatiionAdvice2<,,>), true);
    serviceCollection.ConfigureInterface<InterfaceY>().ConfigureMethod(o => o.MethodA()).AddSolidProxyAdvice(typeof(InvocatiionAdvice3<,,>), true);
    serviceCollection.ConfigureInterface<InterfaceY>().ConfigureMethod(o => o.MethodB()).AddSolidProxyAdvice(typeof(InvocatiionAdvice4<,,>), true);
    serviceCollection.ConfigureInterface<InterfaceZ>().ConfigureMethod(o => o.MethodC()).AddSolidProxyAdvice(typeof(InvocatiionAdvice3<,,>), true);
    serviceCollection.ConfigureInterface<InterfaceZ>().ConfigureMethod(o => o.MethodC()).AddSolidProxyAdvice(typeof(InvocatiionAdvice4<,,>), true);

The implementation is invoked by an advice placed last in the advice pipeline:

    public async Task<TAdvice> Handle(Func<Task<TAdvice>> next, ISolidProxyInvocation<TObject, TMethod, TAdvice> invocation)
    {
      var impl = (TObject)ImplementationFactory.Invoke(invocation.ServiceProvider);
      var res = (TMethod)MethodInfo.Invoke(impl, invocation.Arguments);
      return await s_converter.Invoke(res);
    }


### SolidConfigurationBuilder
When the call is delegated to an advice it is sometimes neccessary to configure some settings for that advice. One example might be when we want to use some sort of transport and have to configure the host where the implementation resides. The host setting may be configured at the different scopes by using the SolidConfigurationBuilder.

    var cb = serviceCollection.GetSolidConfigurationBuilder();

Consider the following interface and advice:
  
    public interface IConfiguration
    {
      string GetGlobalValue();
      string GetAssemblyValue();
      string GetInterfaceValue();
      string GetMethodValue();
    }
    public class ConfigurationAdvice<TObject, TMethod, TAdvice> : ISolidProxyInvocationStep<TObject, TMethod, TAdvice> where TObject : class
    {
      public Task<TPipeline> Handle(Func<Task<TAdvice>> next, ISolidProxyInvocation<TObject, TMethod, TAdvice> invocation)
      {
        var key = invocation.SolidProxyInvocationConfiguration.MethodInfo.Name;
        key = key.Substring(3);
        key = key.Substring(0, key.Length-5);
        return Task.FromResult(invocation.SolidProxyInvocationConfiguration.GetValue<TPipeline>(key, true));
      }
    }

By registering configuration values in the different scopes we can share and override settings between handlers and invocations. Use the following syntax to register the settings.

    services.GetSolidConfigurationBuilder().SetValue("Global", "GlobalValue");
    services.GetSolidConfigurationBuilder().ConfigureInterface<IConfiguration>().ParentScope.SetValue("Assembly", "AssemblyValue");
    services.GetSolidConfigurationBuilder().ConfigureInterface<IConfiguration>().SetValue("Interface", "InterfaceValue");
    services.GetSolidConfigurationBuilder().ConfigureInterface<IConfiguration>().ConfigureMethod(o => o.GetMethodValue()).SetValue("Method", "MethodValue");

Then build the service provider and get the values:

    var sp = services.BuildServiceProvider();

    Assert.AreEqual("GlobalValue", sp.GetRequiredService<IConfiguration>().GetGlobalValue());
    Assert.AreEqual("AssemblyValue", sp.GetRequiredService<IConfiguration>().GetAssemblyValue());
    Assert.AreEqual("InterfaceValue", sp.GetRequiredService<IConfiguration>().GetInterfaceValue());
    Assert.AreEqual("MethodValue", sp.GetRequiredService<IConfiguration>().GetMethodValue());

## Configuration first
Using strings as configuration keys can be error prone. Its usually better to use the "nameof" or "typeof" directives in order to keep the references up to date when refactoring. Another way of dealing with settings is to use properties in an interface.

We have a proxy that can delegate all calls to the configuration settings so why not use that when we configure the advices. Accessing the property in the advice configuration interface will query the settings scope for the 

    "{methodInfo.DeclaringType.FullName}.{methodInfo.Name.Substring(4)}"'

key. Using the return or parameter type of the method to determine storage type.

By adding a configuration method to the advice we can determine which configuration that goes with which advice. 

    public class InvocationAdvice<TObject, TRet...
    {
      public void Configure(IInvocationAdviceConfiguration config) ...
    }

Instead of using the lamdas to configure the handlers we can now use the settings interface. Consider a caching handler:

    public interface ICacheSettings : ISolidProxyInvocationAdviceConfig {
      TimeSpan CacheTimeout { get; set; }
    }
    public class CacheInvocationAdvice<TObject, TRet...
    {
      public void Configure(ICacheSettings config) {
        CacheTimeout = config.CacheTimeout;
      }
      ...
    }

The CacheInvocationAdvice is only injected in the call pipeline if the configuration has enabled it. So how do we enable it?

    services.GetSolidConfigurationBuilder()
      .ConfigureAdvice<ICacheSettings>().Enabled = true;

Will enable the cache handler on all the interfaces in the IoC container.

    services.GetSolidConfigurationBuilder()
      .ConfigureInterface<ITestInterface>()
      .ConfigureAdvice<ICacheSettings>().Enabled = false;

Will disable the cache for the ITestInterface. All other instances will have the cache enabled.

Each method keeps it´s own list of steps to invoke. The step instances are created the first time the method is invoked and cached in the runtime settings. Disabling a step using the settings interface will remove(not add) the step from the advice pipeline.

Since the settings interface access the underlying configuration settings dynamically you will probably get better performance by copying the settings into the handler in the constructor as in the exaple above.
