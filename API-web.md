#API web
1. <a href="#signIn">Sign In</a>

<a name="signIn" />
# Sign In
POST /signIn
**Request headers:**
```
{ "Authorization":"basic" + base64.encode(user + ":" + password) }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
**Headers:** `{ "Token":"" }` **Body:**`{ "userName":"", "email":"", "type":"" }` | A string with a description message.

*Note: Type values can be: 'professor', 'maintenance', 'admin'.*

Nota provisional, para todas las peticiones posteriores estando logeado se necesitará enviar el siguiente header:
`{ "Authorization": "Bearer " + token }`