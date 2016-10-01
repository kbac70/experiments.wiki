When experimenting with application throttling I came across the [leaky bucket](https://en.wikipedia.org/wiki/Leaky_bucket) as a meter algorithm and thought of implementing it.

The throttle package comes already pre-configured but allows plenty of freedom for those who want to customise it.

To use the algo simply employ **Meter.java** as follows:
* Ensure access to the long lived meter instance e.g. by instantiating it within an execution context
```java
    Meter meter = new Meter();
```
* Pass identifying key and specify maximum number of requests allowed for it
```java
    // ...
    Map.Entry<String, Long> requestLimits = ...
    final String REQUEST_ID = requestLimits.getKey();
    final Long MAX_REQUEST_COUNT = requestsLimits.getValue(); 
    // ...
    if (meter.shouldThrottle(REQUEST_ID, MAX_REQUEST_COUNT)) {
        // it should be stopped
    } else {
        // it may continue
    }
```
* You are done :smiley:

For all configuration options check unit tests and java doc provided.

Enjoy!

<a href="https://sites.google.com/site/gadgetskbac70">Krzysztof</a>