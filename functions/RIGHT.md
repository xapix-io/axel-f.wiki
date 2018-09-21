# The RIGHT Function 

`RIGHT` returns the rightmost segment of a string, as specified by a segment position argument. 

## Syntax

`RIGHT(arg1, arg2)`
* `arg1` is the string to be segmented 
* `arg2` is optional, and is the point from the right at which to segment the strings (defaults to 1)

## Uses

Let's say we're given a response with an id:

```json
{  
   "data":{  
      "ids":{  
         "id_1": "1anb4amca051"
      }
   }
}
```  


If we are only interested in the last 5 digits of the id, we can get them with `RIGHT`: 
  
`RIGHT(data.ids.id_1, 5)`
  
which returns `ca051`.

## Notes 

To get characters from the left side of a string, use [`LEFT`](https://github.com/xapix-io/xapix/wiki/Axel-F:-LEFT)

Unlike `LEFT`, the segment position argument for `RIGHT` is counted from right to left, as opposed to left to right. 
