Standard out logs within psi-probe are treated as living in ${catalina.base}/logs.  Therefore, it is possible to add any mising log by modifying stdoutFiles located in 'spring-probe-resources.xml'.

Simply add additional needed values to the list shown below to make the logs available.

```xml
    <bean id="logResolver" class="psiprobe.beans.LogResolverBean">
        <property name="containerWrapper" ref="containerWrapper"/>
        <property name="stdoutFiles">
            <list>
                <value>catalina.out</value>
                <value>wrapper.log</value>
                <value>stdout.log</value>
                <value>stdout.err</value>
            </list>
        </property>
    </bean>
```

However, one might like built in support. For that, please feel free to offer pull requests with built in functionality reading logs off classpath for various types.