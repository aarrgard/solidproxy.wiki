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