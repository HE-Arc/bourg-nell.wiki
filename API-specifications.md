Welcome on the API explanation page !
---
Here you will find some general information about the API.

## Request and response Format
All the request and response content are JSON objects.
## API URL
#### Base URL
(https://bourgnell.srvz-webapp.he-arc.ch/)[`https://bourgnell.srvz-webapp.he-arc.ch/`] (try it for a little surprise 😉)

### Example request
Here you can find some basic examples to use the API :
#### Login
`https://bourgnell.srvz-webapp.he-arc.ch/users/login`

#### Create account
`https://bourgnell.srvz-webapp.he-arc.ch/users/create`

#### Logout
`https://bourgnell.srvz-webapp.he-arc.ch/users/logout`

And many more. To know every route and request who are possible you can consult the following pages :
* ### [games routes](API-Spec-games)
* ### [users routes](API-Spec-users)
* ### [login routes](API-Spec-login)



## Authentication error
When you will try to make a request on a route who needs authenticated user without a JWT you will get a 400 error with a JSON message as you can see here.

### Error response JSON
```json
{
    "error": "invalid token"
}
```
