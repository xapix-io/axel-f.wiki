# The OBJECT.MERGE Function
###### Function Group: Object
`OBJECT.MERGE` merges two or more objects. If the same key is present in multiple objects, the mapping will default to left-to-right precedence. 

## Syntax

`OBJECT.MERGE([arg1...], arg2(_))`
* `arg1` is an arbitrary number of objects or key value pairs.
* _ is the dynamic reference to the elements of arg2
* `OBJECT.MERGE` can take an arbitrary number of arguments

## Uses

Let's say we're given a response with some vehicle performance information that looks like this:

```json
{
  "data": {
    "vehicle_performance_metrics": [{
      "vin": "3VWJP7AT9CM624721",
      "vehicle": {
        "fuel_efficiency": 95,
        "breaking_time": 2400
      },
      "auxiliary": {
        "fuel_efficiency": 95,
        "breaking_time": 2400
      }
    }]
  }
}

```

If we want to merge the vehicles VIN into the `vehicle` hash, we can used the `OBJECT.MERGE` function like this:

`OBJECT.MERGE(data.vehicle_performance_metrics.vehicle, {{"VIN", data.vehicle_performance_metrics.vin}})`

In the above case, the first argument is a hash referenced in the context. 

This would return `{{"VIN": "3VWJP7AT9CM624721",  "fuel_efficiency": 95, "breaking_time": 2400 }}`.
