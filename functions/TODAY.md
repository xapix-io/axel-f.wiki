# The TODAY Function
###### Function Group: Date
`TODAY` returns the current date, as a date value.

## Syntax

`TODAY()`
* `TODAY` takes no arguments, and always returns the current date.

## Uses

If we received some incomplete data and wanted to inject a timestamp, we could do so with `TODAY`:

```json
{  
   "data":{  
      "VIN": "4T1SV22E3MU392268",
      "date_requested": null
   }
}
```

We can use `TODAY` to set the value of the `date_requested` field. Calling `TODAY` would return something like:

`2019-05-22T00:00:00.000Z`

The structure of the date response returned follows the ISO 8601 standard.
