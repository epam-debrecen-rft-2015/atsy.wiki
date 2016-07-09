## Why we need this line in the PersistenceConfiguration class in flyway() method?

`((AbstractEnvironment) env).getPropertySources().addBefore("servletContextInitParams", ((AbstractEnvironment) env).getPropertySources().get("systemProperties"));`





Earlier we defined in the web layer in the web.xml file:
    
<context-param>

    <param-name>spring.profiles.active</param-name>
    <param-value>production</param-value>

</context-param>


Maybe we did not want to do it.

We wanted to load profile from system properties.

If we did not define a profile in the system properties then we wanted to use a default profile: production.

Perhaps, we wanted to define(not an active profile only a default profile with value: production):
<context-param>

    <param-name>spring.profiles.default</param-name>
    <param-value>production</param-value>

</context-param>


