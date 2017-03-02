#API web
1. <a href="#signIn">Sign In</a>
1. <a href="#feedack">Feedback</a>

<a name="signIn" />
#1. Sign In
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

<a name="feedback" />
#2. Feedback
POST /reportFeedback

**Request body:**
```json
{ "description":"", "location":"" }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.
