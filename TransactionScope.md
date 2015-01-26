**TransactionScope** is a class implementing spring Scope interface.

This custom implementation of spring framework Scope interface is aiming to help with life time management of the beans whose lifetime should be bound to the lifetime of the current transaction.

I have found it useful, when implementing thin and ad-hoc caching layer, which ensures read consistency for the duration of current transaction’s lifetime. The implementation is hooking into Spring framework and requires its basic packages.

To effectively use the TransactionScope perform the following actions: 
- Add TransactionScope to your project
- Hook it in spring context
```xml
    <bean id="txScope" class="org.kbac.spring.scope.TransactionScope"/>
    <bean class="org.springframework.beans.factory.config.CustomScopeConfigurer">
        <property name="scopes">
            <map>
                <entry key="tx">
                    <ref bean="txScope"/>
                </entry>
            </map>
        </property>
    </bean>
```
- Bind it to your beans
```xml
   <bean id="scopedCacheManager" class="org.springframework.cache.support.SimpleCacheManager" scope="tx">
        <property name="caches">
            <set>
                <bean class="org.springframework.cache.concurrent.ConcurrentMapCacheFactoryBean" p:name="counters"/>
            </set>
        </property>
        <aop:scoped-proxy /> <!-- do not forget to make the cacheManager into the proxy -->
    </bean>
```
- Annotate your classes
```java
  ...
    @Override
    @Cacheable(value = "counters", key = "#name", cacheManager = "scopedCacheManager")
    public Counter getCounterCachedLocally(String name) {
        return getCounterSlowly(name);
    }
  ...
```
- You are done :smiley: 

We have used it with the spring native caching annotations which are made available since v3.1 of the spring framework. 

*Please take a look at the test section of the sources to see how the TransactionScope can be hooked, setup and utilised*. 

Enjoy! 

<a href="https://sites.google.com/site/gadgetskbac70">Krzysztof</a>