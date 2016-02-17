# NMetrics Overview

NMetrics is a library to support Experiment Driven Development. The goal is to create a lightweight library for custom code instrumentation. The library is a direct port of the java [dropwizard/metrics](http://github.com/dropwizard/metrics) library. 

## Architecture

There are three types of objects fundamental to NMetrics: the Metric Registry, Reporters and Metrics. A metric is an object used for measuring something. The Metric Registry is used to store and create new metric instances. The reporter contains a reference to the Metric Registry and handles exporting the data. 

