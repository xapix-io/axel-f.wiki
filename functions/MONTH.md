# The MONTH Function
###### Function Group: Date
`MONTH` takes a date and returns an integer representing the month of the year on which it falls.

## Syntax

`MONTH(arg1)`
* `arg1` is a date object or a function that resolves to a date object

## Uses

To get the current month, we can call `MONTH` with an argument of a date object.  

For instance, if we want to find the current month, we can call `MONTH(TODAY())`, with the [`TODAY`](./TODAY) function being the argument. This will return an integer representing the current month.

If it is the last month of the year, `MONTH(TODAY())` will return `12`.

The structure of the date response returned follows the ISO 8601 standard.
