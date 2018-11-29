# The BASE64DECODE Function
###### Function Group: Text
`BASE64DECODE` returns the decoded contents of a given base64 encoded string.

## Syntax

`BASE64DECODE(arg1)`
* `arg1` is a base64 encoded string

## Uses

Let's say we receive some user information like that shown below:

```json
{  
   "data":{  
      "user":{  
         "authorization": "Bearer c2VjcmV0X3VzZXJuYW1lOnNlY3JldF9wYXNzd29yZA=="
      }
   }
}
```  

If we want to decode that user token into human-readable information, we can use `BASE64DECODE`:

`BASE64DECODE(REPLACE(data.user.authorization, 0, 7, ""))`

This will return `secret_username:secret_password`.

## Notes

To perform the opposite operation, base64 encoding a given string, use [`BASE64ENCODE`](./BASE64ENCODE)
