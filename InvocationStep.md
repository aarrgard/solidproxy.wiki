# InvocationStep
An invocation step corresponds to the Middelware in an Asp.Net Core application. A step can be registered and configured at different scopes so that they can share information such as settings.

## Invocation Scopes and settings
The five invocation scopes are:
* Global
* Assembly
* Interface
* Method
* Runtime

Only the Global->Method scopes can be configured programatically. Once the application has started the runtime scope may be used to cache settings provided in any of the lower scopes or instances resolved by the IoC container.

When an invocation step evaluates it can search for settings in the different scopes. Starting from the Runtime scope and moving up through the Method, Interface, Assembly and then finally the global scope.

Invocation steps may be regared as just a setting. Each scope has it´s own list(ordered) of steps that should be invoked when the method is invoked. The invocation starts at the Global scope and calls all the steps there. We then look at the assembly level for the steps registered there and so forth.

The following picture illustrates how the handlers are invoked:

![solidproxy-invocationstep.png](solidproxy-invocationstep.png)

To add and invocation handler to the global scope do:

    serviceCollection.AddSolidProxyInvocationStep(typeof(MyHandler<,,>), mi => InvocationStepScope.Global);

This will replace all the interfaces registered in the service collection with a proxy that delegates the call to the invocations steps and then to the implementation.

### SolidConfigurationBuilder
When the call is delegated to a handler it is sometimes neccessary to configure some settings for that hander. One example might be when we want to use some sort of transport and have to configure the host where the implementation resides. The host setting may be configured at the different scopes by using the SolidConfigurationBuilder.

    var cb = serviceCollection.GetSolidConfigurationBuilder();

Consider the following interface and handler:
  
    public interface IConfiguration
    {
      string GetGlobalValue();
      string GetAssemblyValue();
      string GetInterfaceValue();
      string GetMethodValue();
    }
    public class ConfigurationHandler<TObject, TReturnType, TPipeline> : ISolidProxyInvocationStep<TObject, TReturnType, TPipeline> where TObject : class
    {
      public Task<TPipeline> Handle(Func<Task<TPipeline>> next, ISolidProxyInvocation<TObject, TReturnType, TPipeline> invocation)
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

We have a proxy that can delegate all calls to the configuration settings so why not use that when we configure the handlers. Accessing the property in the interface will query the settings scope for the 

    "{methodInfo.DeclaringType.FullName}.{methodInfo.Name.Substring(4)}"'

key. Using the return or parameter type of the method to determine storage type.

By adding a configuration method to the step we can determine which configuration that goes with which step. 

    public class InvocationStep<TObject, TRet...
    {
      public void Configure(IInvocationStepConfiguration config) ...
    }

Instead of using the lamdas to configure the handlers we can now use the settings interface. Consider a caching handler:

    public interface ICacheSettings : ISolidProxyInvocationStepConfig {
      TimeSpan CacheTimeout { get; set; }
    }
    public class CacheInvocationStep<TObject, TRet...
    {
      public void Configure(ICacheSettings config) {
        CacheTimeout = config.CacheTimeout;
      }
      ...
    }

The CacheInvocationStep is only injected in the call pipeline if the configuration has enabled it. So how do we enable it?

    services.GetSolidConfigurationBuilder()
      .ConfigureStep<ICacheSettings>().Enabled = true;

Will enable the cache handler on all the interfaces in the IoC container.

    services.GetSolidConfigurationBuilder()
      .ConfigureInterface<ITestInterface>()
      .ConfigureStep<ICacheSettings>().Enabled = false;

Will disable the cache for the ITestInterface. All other instances will have the cache enabled.

### In which scope is the handler placed?
If you use the lamda function to register a handler the lamda function returns a scope where the handler is placed. Using the interface syntax the hander is placed in the first scope where the configuration is applied. ie. If you configure the handler using an interface from the assembly scope the handler will be placed there. If you select a method on an interface only that method will get the handler in it´s pipeline.

Each method keeps it´s own list of steps to invoke. The step instances are created the first time the method is invoked and cached in the runtime settings. Disabling a step using the settings interface will remove the step from the pipeline.

Since the settings interface access the underlying configuration settings dynamically you will probably get better performance by copying the settings into the handler in the constructor.
