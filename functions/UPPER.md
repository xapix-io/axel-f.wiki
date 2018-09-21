# The UPPER Function 

`UPPER` converts a given string to uppercase. 

## Syntax

`UPPER(arg1)`
* `arg1` is the string to be lowercased 

## Uses

Let's say we receive an api response , as below:

```json
{  
   "data":{  
      "trip":{  
         "summary": "the trip was good as measured by standard metrics"
      }
   }
}
```  

To make it uppercase, we can use `UPPER`: 
  
`UPPER(data.trip.summary)`
  
which returns `"THE TRIP WAS GOOD AS MEASURED BY STANDARD METRICS"`.

## Notes 

For a function that sets all characters in a string to lowercase, use [`LOWER`](https://github.com/xapix-io/xapix/wiki/Axel-F:-LOWER)