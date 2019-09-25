# The WALK Function

###### Function Group: Collection

`WALK` traverses a data structure at a given level of depth and applies a given function to all leaf nodes. With a depth argument supplied, `WALK` will travel to the level of depth supplied and execute the function argument. Without the depth argument, the function argument will be applied recursively to all leaf nodes.

## Syntax

### Arity

###### Arity: 2

`WALK(arg1, arg2)`

-   arg1 is a function to apply to all leaf nodes within arg2
-   arg2 is a collection

###### Arity: 3

`WALK(arg1, arg2)`

-   arg1 is a function to apply to all leaf nodes within arg2
-   arg2 is an integer representing the level of depth
-   arg3 is a collection

## Uses

Given the following data structure:

```json
{
  "users": {
    "user_one": {
      "first_name": "Andrey",
      "last_name": "Rudenko"
    },
    "user_two": {
      "first_name": "Kirill",
      "last_name": "Chernyshov"
    }
  }
}
```

Let's say we wanted to uppercase the names of some users from the data structure above.

We could write the function `WALK(UPPER, 2,  users)`.

This would return:

```json
{
  "users": {
    "user_one": {
      "first_name": "ANDREY",
      "last_name": "RUDENKO"
    },
    "user_two": {
      "first_name": "KIRILL",
      "last_name": "CHERNYSHOV"
    }
  }
}
```

We can also use `WALK` with three arguments. Given the following data structure:

```json
{
  "users": {
    "alpha": {
      "user_one": "ANDREYRUDENKO"
    },
    "beta": {
      "active":
      {
        "user_one": "KIRILLCHERNYSHOV"
      },
      "inactive": {
        "user_one": "CHRISTOPHERKLAUS"
      }
    }
  }
}
```

We could lowercase all of the names in the above list with `WALK(LOWER, users)`. This would return:

```json
{
  "users": {
    "alpha": {
      "user_one": "andreyrudenko"
    },
    "beta": {
      "active":
      {
        "user_one": "kirillchernyshov"
      },
      "inactive": {
        "user_one": "christopherklaus"
      }
    }
  }
}
```
