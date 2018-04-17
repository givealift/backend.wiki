
***

# POST ../api/user/signup

## Description:
Creates user.
## Body:
```
{
  "username":USERNAME,
  "password":PASSWORD   
} 
``` 
## Example:
http://localhost:8080/api/user/signup
```
{
  "username":"admin",
  "password":"admin"   
}
``` 

***

# POST ../api/authenticate
Log in. Returns token. To authorize request add Header `Authorization : Bearer TOKEN `.
## Body:
```
{
  "username":USERNAME,
  "password":PASSWORD   
} 
``` 
## Example:
http://localhost:8080/api/authenticate
```
{
  "username":"admin",
  "password":"admin"   
}
``` 

***

# GET ../api/facebook/url

## Description:
Returns _URL_ under which the user should be redirected when logging in.
## Example:
http://localhost:8080/api/facebook/url

