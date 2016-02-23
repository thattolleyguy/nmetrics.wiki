There are 5 types of metrics
* [Gauge](#Gauge)
* [Counter](#Counter)
* [Meter](#Meter)
* [Histogram](#Histogram)
* [Timer](#Timer)

### Gauge

A gauge is an instantaneous measurement of a value. To create a gauge, you must provide a Func<T>. This function is evaluated to generate the value of the gauge. 

```csharp
MetricRegistry registry = new MetricRegistry();
Gauge gauge = registry.Gauge("Queue.Count", () => queue.Count);
```

This gauge would return the count of the queue every time the ````gauge.Value```` is called.


### Counter

A counter is similar to a gauge in that it is a numeric value. The difference is that you interact with a counter by incrementing or decrementing it's value; you never set it directly.

```csharp
MetricRegistry registry = new MetricRegistry();
Counter counter = registry.Counter("MyCounter");

counter.Increment(); // increases the counter value by 1
counter.Increment(10); // increases the counter value by 10
counter.Decrement(); // decreases the counter value by 1
counter.Decrement(10); // decreases the counter value by 10
```

The value of a counter can be obtained by calling ````counter.Count````.

### Meter

A meter is used for measure the rate at which an event has occurred. 

### Histogram



### Timer