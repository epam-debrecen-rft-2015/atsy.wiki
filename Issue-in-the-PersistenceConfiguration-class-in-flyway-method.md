## Why we need this line in the PersistenceConfiguration class in flyway() method?

`((AbstractEnvironment) env).getPropertySources().addBefore("servletContextInitParams", ((AbstractEnvironment) env).getPropertySources().get("systemProperties"));`





Earlier we defined in the web layer in the web.xml file:
    
<context-param>

    <param-name>spring.profiles.active</param-name>
    <param-value>production</param-value>

</context-param>



But the 'production' is not the right value.
We will have to replace it to 'integration' and then the mentioned line will be not required or necessary.
