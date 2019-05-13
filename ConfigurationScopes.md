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

![solidproxy-configurationscopes.png](solidproxy-configurationscopes.png)