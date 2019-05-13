# Configuration scopes
There are four scopes that can hold the configuration for the advices when setting up the proxies. These scopes are

* Global
* Assembly
* Interface
* Method

Some IoC containers support multiple registrations for the same interface. The solid proxy infrastructure supports very little support for those types of registrations. However when the concrete instances of the proxy is created they can use different runtime configurations. There are two types of runtime configurations

* Interface
* Method

When a proxy is created it uses the runtime version of the interface configuration. The relationships between the scopes are depicted below.

![solidproxy-configurationscope.png](solidproxy-configurationscope.png)

When we resolve an instance for the first time we setup a configuration for that registration. The runtime interface configuration has a lamda function that creates the actual instance. This lamda function may be overridden in any of the method configurations. Since the method scope configuration is used before the interface scope all the registrations will have the same implementation if the method specifies one.

    container.AddTransient<Interface1, Implemetation1>();
    container.AddTransient<Interface1, Implemetation2>();
    container.GetSolidProxyConfiguration()
        .ConfigureInterface<Interface1>()
        .ConfigureMethod(_ => _.DoX())
        .ConfigureAdvice<ISolidProxyInvocationImplAdviceConfig>()
        .ImplementationFactory = sp => sp.GetRequiredService<Implementation3>();

Invoking "DoX" on any on the resolved implementations you will end up in the "Implementation3" instance. Invoking any other method you will end up in the implementation registered in the IoC container(Implementation1 or 2).

When the internals of the SolidProxy configuration scans the registrations in the IoC container it configures the proxy configuration by invoking:

    .ConfigureInterface<ProxyInterface>()
        .ConfigureAdvice<ISolidProxyInvocationImplAdviceConfig>()
        .ImplementationFactory = sp => sp.GetRequiredService(...);

For the .net core standard IoC container the registration is transformed according to:
 1. Registration has a lamda function - use that function
 2. Registration has an instance - use that instance
 3. Registration has an implementation type - make sure that the implementation type is registred - use it.