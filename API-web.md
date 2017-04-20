# API web
1. <a href="#signIn">Sign In</a>
1. <a href="#report">Report</a>
1. <a href="#list">List and filter reports</a>
1. <a href="#state">Manage report state</a>
1. <a href="#woker">Assign worker to report</a>
1. <a href="#listWokers">List all the workers in the system</a>
1. <a href="#locationFromCoords">Get location information from specific coordinates</a>
1. <a href="#reportsOfWorker">List reports of a worker</a>
1. <a href="#markReport">Mark report as DONE or TROUBLE</a>
1. <a href="#availableHours">List available hours</a>
1. <a href="#listReservations">List pending reservations</a>
1. <a href="#requestReservation">Request reservation</a>
1. <a href="#approveOrDenyReservation">Approve/deny reservation</a>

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
**Headers:** `{ "Token":string }` **Body:**`{ "email":string, "type":string }` | A string with a description message.

*Note: Type values can be: 'professor', 'maintenance', 'admin'.*

# 2. Report
<a name="report" />

POST /report

**Request body:**
```
{ "description":string, "location":string}
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 3. List and filter reports
<a name="list" />

GET /listReports

**Request headers**
```
{ "Authorization": "Bearer " + token, "location":string }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "reports":[{ "state":string, "worker":string, "description":string, "title":string, "location":string, "id":number }] }` | A string with a description message.

*Note: A request with a location field equal to 0 or blank will result in a response with all of the reports.*

# 4. Manage report state
<a name="state" />

PUT /state

**Request headers**
```
{ "Authorization": "Bearer " + token }
```
**Request body:**
```
{ "id":number, "state":string }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 5. Assign worker to report
<a name="worker" />

PUT /assignWorker

**Request headers**
```
{ "Authorization": "Bearer " + token }
```
**Request body:**
```
{ "id":number, "worker":number }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 6. List all the workers in the system
<a name="listWorkers" />

GET /listWorkers

**Request headers**
```
{ "Authorization": "Bearer " + token }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "workers":[{"id":long, "email":string, "name":string}] }` | A string with a description message.

# 7. Get location information from specific coordinates
<a name="locationFromCoords" />

GET /locationFromCoords

**Request headers**
```
{ "x":number, "y":number, "buildingFloors":[ string ] }
```
**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "id":string, "type":string, "name":string }` | A string with a description message.

# 8. List reports of a worker
<a name="reportsOfWorker" />

GET /listWorkerReports

**Request headers**
```
{ "Authorization": "Bearer " + token, "location":string }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "reports":[{ "description":string, "title":string, "location":string, "id":number }] }` | A string with a description message.

# 9. Mark report as DONE or TROUBLE
<a name="markReport" />

PUT /markReport

**Request headers**
```
{ "Authorization": "Bearer " + token }
```
**Request body:**
```
{ "idReport":number, "done":boolean }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 10. List available hours
<a name="availableHours" />

GET /availableHours

**Request headers**
```
{ "location": string, "day": number, "month": number }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{"availableHours": [boolean]}` | A string with a description message.

*Note: [availableHours] is a 24-length boolean array. A true value will imply an available hour.*

# 11. List pending reservations
<a name="listReservations" />

GET /listReservations

**Request headers**
```
{ "Authorization": "Bearer " + token, "location":string }
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{"reservations": [{"id": number, "location": string, "day": number, "month": number, "professor": boolean, "email": string, "description": string}] }` | A string with a description message.

*Note: A request with a location field equal to 0 or blank will result in a response with all of the reports.*

# 12. Request reservation
<a name="requestReservation" />

POST /reservation

**Request body:**
```
{ "location": string, "day": number, "month": number, "email": string, "description": string, "requestedHours": [boolean] }
```
*Note: [requestedHours] is a 24-length boolean array. A true value will imply a requested hour.*

**Response:**

Status 200: | Status 404: 
----------- | -----------
A string with a description message. | A string with a description message.

# 13. Approve/deny reservation
<a name="approveOrDenyReservation" />

PUT /reservation

**Request headers**
```
{ "Authorization": "Bearer " + token }
```
**Request body:**
```
{ "id": number, "approved": boolean}
```

**Response:**

Status 200: | Status 404: 
----------- | -----------
`{ "deletedRequests": [number]}` | A string with a description message.

*Note: [deletedRequests] is an array with all the IDs of the reservations that are no longer able to be approved and have been deleted.*