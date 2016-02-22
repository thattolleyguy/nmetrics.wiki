## Gathering Metrics

In order to start gathering metrics you must create an instance of the MetricRegistry.

```csharp
MetricRegistry registry = new MetricRegistry();
```

From there you use the registry to create new metric instances. In order to create a new metric you must provide a unique string for the name or an instance of MetricName. For example if you wanted to create a counter metric you could use the following code.

```csharp
MetricRegistry registry = new MetricRegistry();
Counter counter = registry.Counter("mycounter");
```

If a metric of that name has already been created for that type, it is returned. If a metric of that name for a different type has been created, an exception is thrown. **You cannot have two metrics of different types with the same name.** 

```csharp
MetricRegistry registry = new MetricRegistry();
Counter counter = registry.Counter("mymetric");
Meter meter = registry.Meter("mymetric"); //This will throw an exception
```

See [Metric Types](Metric-Types) for more detailed information about each type of metric.

## Reporting Metrics

