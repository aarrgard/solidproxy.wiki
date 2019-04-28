# Setup
The core part of the solid proxy relies on the [DynamicProxy](https://github.com/castleproject/Core/blob/master/docs/dynamicproxy.md) implemented by [http://www.castleproject.org/](http://www.castleproject.org/). This allows us to use different IoC containers. The core implementation uses the [IServiceProvider](https://docs.microsoft.com/en-us/dotnet/api/system.iserviceprovider.getservice) to get services from the IoC container which most providers support. If not it is quite simple to write your own.

## Frameworks
The proxy is primarily intended to run in a .Net Core environment. All of the projectse targets .Net standard 2.0 so there shouldn´t be any problem using it in any of the frameworks compatible with that version.

## Container support
There is "out of the box" support for the [Dependency Injection](https://github.com/aspnet/Extensions/tree/master/src/DependencyInjection) extensions in .Net Core. By using the abstractions it should be possible to use any of the IoC containers that supports these abstractions. The SolidProxy.MicrosoftDI uses these abstractions to configure the container.

## Add references to the project
Add the following nuget packages to your project
* SolidProxy.MicrosoftDI
* Microsoft.Extensions.DependencyInjection

## Configuring the container
So the basic setup involves:

1. Create the IoC container
1. Populate the container with your interfaces and implementations
1. Implement the handlers.
1. Apply AOP rules to registered types
   1. Select which handler that should be injected
   1. Select the rules that the handler applies to
   1. Select in which scope that the handler shold be registered.
1. Instantiate the service provider. 
1. Use the the service provider. 

### 1. Create the container
In this example we assume that you use the Microsoft.Extensions.DependencyInjection nuget package.

    var services = new ServiceCollection();

### 2. Populate the container with your interfaces and implementations
Register some types

    ....
    public interface ITransientInterface{ 
      int GetValue();
    }
    public interface ISingletonInterface{ 
      int GetValue();
      int GetNotImplementedValue();
    }
    ...
    services.AddSingleton<ITransientInterface>();
    services.AddTransient<ISingletonInterface>();
    ...

Notice that we also create an attribute that we will use later to select the methods that we want to intercept.

### 3. Implement the handlers.
A very simple handler that always returns the default value of a method may look like this:

    public class Handlers<TObject, TReturnType, TPipeline> : ISolidProxyInvocationStep<TObject, TReturnType, TPipeline> where TObject : class
    {
        public Task<TPipeline> Handle(Func<Task<TPipeline>> next, ISolidProxyInvocation<TObject, TReturnType, TPipeline> invocation)
        {
           return Task.FromResult(default(TPipeline));
       }
    }

### 4. Apply AOP rules to registered types
Now we are ready to register the handlers in the IoC container.

    services.AddSolidProxyInvocationStep(typeof(Handler<,,>), mi => mi.Name == "GetValue" ? SolidScopeType.Method : SolidScopeType.None);

The IServiceCollection has an extension method AddSolidProxyInvocationStep that scans the registered types and calls the delegate for each method on the registered service. By returning one of the scopes 
  * None 
  * Global
  * Assembly 
  * Interface
  * Method 

the handler will be added to a list in that scope. 
The "None" scope means that the implementation will be left alone - ie as it was registered in the first place. All the other scopes will replace the implementation with a proxy and setup a call pipeline for the implementation.

### 5. Instantiate the service provider. 

    var sp = services.BuildServiceProvider();

### 6. Use the the service provider. 

    sp.GetRequiredService<ITransientInterface>().GetValue(); // returns 0
    sp.GetRequiredService<ISingletonInterface>().GetValue(); // returns 0
    sp.GetRequiredService<ITransientInterface>().GetNotImplementedValue(); // throws NotImplemented exeption
