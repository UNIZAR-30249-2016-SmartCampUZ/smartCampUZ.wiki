# API web
1. <a href="#signIn">Sign In</a>
1. <a href="#feedack">Feedback</a>
1. <a href="#list">List and filter feedback</a>

<a name="signIn" />

# 1. Sign In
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

# 2. Feedback
POST /reportFeedback

**Request body:**
```json
{ "description":"", "location":"" }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

<a name="list" />

# 3. List and filter feedback
POST /listFeedback

**Request headers**
```json
{ "Authorization": "Bearer " + token }
```
**Request body:**
```json
{ "location":"" }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "feedbacks":[{"state":"", "worker":"", "description":"", "title":"", "location":""}] }` | A string with a description message.

*Note: A request with an empty location field will result in a response with all of the feedbacks.*
