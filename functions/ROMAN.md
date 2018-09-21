# The ROMAN Function 

`ROMAN` returns the Roman numeral representation of a numerical value. 

## Syntax

`ROMAN(arg1)`
* `arg1` is a number

## Uses

Let's say we receive some product information like that shown below:

```json
{  
   "data":{  
      "vehicle":{  
         "stereo":{
            "make": "Bose",
            "model": "Platinum Sound",
            "version":"25"
         }
      }
   }
}
```  

If we wanted to transform that stereo version into something more visually intriguing, we can use `ROMAN`: 

`ROMAN(data.vehicle.stereo.version)`
  
This would return `"XXV"`.

## Notes

To perform the opposite operation, transforming a given Roman numeral into its numerical value, use [`ARABIC`](https://github.com/xapix-io/xapix/wiki/Axel-F:-ARABIC)