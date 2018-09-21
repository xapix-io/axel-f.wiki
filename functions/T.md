# The T Function 

`T` returns a string as text. 

## Syntax

`T(arg1)`
* `arg1` is a string or reference to a string

## Uses

Not commonly used as an explicit function in axel-f (as it doesn't do coercion), it will simply return the text value of a string or object reference: 

```json
{  
   "data":{  
      "driver_name": "error, could not retrieve driver name"
   }
}
```
`T(data.driver_name)`

returns `"error, could not retrieve driver name"`

## Notes

`T` will return an error if it is not passed a string as an argument. 