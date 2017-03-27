# API web
1. <a href="#signIn">Sign In</a>
1. <a href="#feedack">Feedback</a>
1. <a href="#list">List and filter feedback</a>
1. <a href="#state">Manage feedback state</a>
1. <a href="#woker">Assign worker to report</a>
1. <a href="#listWokers">List all the workers in the system</a>
1. <a href="#locationFromCoords">Get location information from specific coordinates</a>

# 1. Sign In
<a name="signIn" />

POST /signIn
**Request headers:**
```
{ "Authorization":"basic" + base64.encode(user + ":" + password) }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
**Headers:** `{ "Token":String}` **Body:**`{ "userName":String, "email":String, "type":String}` | A string with a description message.

*Note: Type values can be: 'professor', 'maintenance', 'admin'.*

# 2. Feedback
<a name="feedback" />

POST /reportFeedback

**Request body:**
```json
{ "description":String, "location":String}
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 3. List and filter feedback
<a name="list" />

GET /listFeedback

**Request headers**
```json
{ "Authorization": "Bearer " + token, "location":String }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "feedbacks":[{"state":String, "worker":String, "description":String, "title":String, "location":String, "id":Integer}] }` | A string with a description message.

*Note: A request with an empty location field will result in a response with all of the feedbacks.*

# 4. Manage feedback state
<a name="state" />

PUT /state

**Request headers**
```json
{ "Authorization": "Bearer " + token }
```
**Request body:**
```json
{ "id":Integer, "state":String }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 5. Assign worker to report
<a name="worker" />

PUT /assignWorker

**Request headers**
```json
{ "Authorization": "Bearer " + token }
```
**Request body:**
```json
{ "id":Integer, "worker":String }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 6. List all the workers in the system
<a name="listWorkers" />

GET /listWorkers

**Request headers**
```json
{ "Authorization": "Bearer " + token }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "workers":[{"id":long, "email":String, "name":String}] }` | A string with a description message.

# 7. Get location information from specific coordinates
<a name="locationFromCoords" />

GET /locationFromCoords

**Request headers**
```json
{ "lat":Integer, "lng":Integer }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
`{"id":String,"type":String,"name":String}` | A string with a description message.
