#API web
1. <a href="#roles">Sign Up/a>
2. <a href="#hecho">Sign In</a>

<a name="roles" />
# Sign Up
POST /signUp
**Request headers:**
```json
{ "user":"", "pass":"", "email":"" }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "user":"", "email":"" }` | A string with a description message.

<a name="roles" />
# Sign In
POST /signIn
**Request headers:**
```
{ "Authorization":"basic" + base64.encode(user + ":" + password) }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "user":"", "email":"" }` | A string with a description message.
