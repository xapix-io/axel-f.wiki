# The JSONDECODE Function
###### Function Group: Text
`JSONDECODE` returns the decoded contents of a JSON encoded string.

## Syntax

`JSONDECODE(arg1)`
* `arg1` is a string

## Uses

Let's say we receive some vehicle information like that shown below:

```json
{  
   "data":{  
      "vehicle": "{\"vehicle\":\"prototype\",\"serial_numbers\":[1,2,3]}" }
   }
}
```  

If we want to decode that user token into human-readable information, we can use `JSONDECODE`:

`JSONDECODE(data.vehicle)`

This will return `{ "model": "prototype", "serial_numbers": [1, 2, 3] }`.

## Notes

To perform the opposite operation, JSON encoding a given string, use [`JSONENCODE`](./JSONENCODE)
