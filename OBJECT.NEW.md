# The OBJECT.NEW Function
###### Function Group: Object
`OBJECT.NEW` generates a new Object from a collection of key/value pairs. If the same key is present in multiple objects, the mapping will default to right-to-left precedence.

## Syntax

`OBJECT.NEW(arg1)`
* `arg1` is a collection of key/value pairs.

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
      "fleet": 113
    }]
  }
}

```

If we want to create a new object, we can used the `OBJECT.NEW` function like this:

`OBJECT.NEW({{data.vehicle_performance_metrics.vin, data.vehicle_performance_metrics.vehicle}})`

This would return `{ "3VWJP7AT9CM624721": { "fuel_efficiency": 95, "breaking_time": 2400 } }`.