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

When an invocation step evaluates it can search for settings in the different scopes starting from the Runtime scope and moving up through the Method, Interface, Assembly and then finally the global scope.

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
    public class ConfiguartionHandler<TObject, TReturnType, TPipeline> : ISolidProxyInvocationStep<TObject, TReturnType, TPipeline> where TObject : class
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
