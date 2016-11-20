//TODO: Bla bla bla and how 2 get key

Temp testing key: `36e6cd13264d42189f58e7d147d8342b`. (Send a HEADER called API with that as the value).

## Endpoints
Below a list of the endpoints, their descriptions, parameters and responses.

### /isBanned
**Description**: Main endpoint, will return a JSONObject pointing out if the user is globally banned.<br>
**Request Type**: **GET**<br>
**ADMIN ENDPOINT**: No.<br>
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `Id` -> A Discord Id for the user or guild you want to look up.<br>
&nbsp; [**R**] `Type` -> The type of the id (Either `Guild` or `User`).<br>
**Example Request**:
```SQL
GET https://api.discordbans.com/isBanned

HEADERS:
  API=your_api_key

GET Params:
  id=87166524837613568
  type=User
```
**Example Response**:
```json
{
  "id": "87166524837613568",
  "type": "USER",
  "banned": false,
  "valid_reports": 1,
  "severity": 4,
  "entries": [
    {
      "uuid": "3a308d62-9b68-4962-b00f-f6e3b0bf0fb5",
      "reported": "87166524837613568",
      "reason": "Testing the API too much",
      "admin": "145783251582189568",
      "state": "APPROVED",
      "severity": "HIGHEST"
    }
  ]
}
```

***

### /getReports
**Description**: This endpoint will return a JSONArray containing all reports for that id.
**Request Type**: **GET**<br>
**ADMIN ENDPOINT**: No.<br>
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `Id` -> A Discord Id for the user or guild you want to look up.<br>
&nbsp; [**R**] `Type` -> The type of the id (Either `Guild` or `User`).<br>
&nbsp; [**O**] `State` -> The state of the report (Can be: `Approved`, `Waiting` or `Denied`)<br>
&nbsp; [**O**] `Severity` -> The severity it got (Can be: `Highest`, `High`, `Normal`, `Low` or `None`)<br>
**Example Request**:
```SQL
GET https://api.discordbans.com/getReports

HEADERS:
  API=your_api_key

GET Params:
  id=87166524837613568
  type=User
  state=Approved
  severity=Highest
```
**Example Response**:
```json
[
  {
    "uuid": "3a308d62-9b68-4962-b00f-f6e3b0bf0fb5",
    "reported": "87166524837613568",
    "reason": "Testing the API too much",
    "admin": "145783251582189568",
    "state": "APPROVED",
    "severity": "HIGHEST"
  }
]
```

***

### /addReport
**Description**: This endpoint is used to add a report.<br>
**Request Type**: **POST**<br>
**ADMIN ENDPOINT**: No.<br>
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `Id` -> A Discord Id for the user or guild you want to look up.<br>
&nbsp; [**R**] `Type` -> The type of the id (Either `Guild` or `User`).<br>
&nbsp; [**R**] `Reason` -> The reason of the report (Often should contain proof).<br>
**Example Request**:
```SQL
POST https://api.discordbans.com/addReport

HEADERS:
  API=your_api_key

POST Params:
  Id=87166524837613568
  Type=User
  Reason=Testing the testuid
```
**Example Response**:
```json
{
  "uuid": "55d200dd-8913-4056-ac25-b23e8b7df356",
  "reported": "87166524837613568",
  "submitter": "87166524837613568",
  "reason": "Testing the testuid",
  "type": "USER",
  "state": "WAITING",
  "severity": "NONE"
}
```

***

### /updateReport
**Description**: This endpoint is used to update reports.<br>
**Request Type**: **POST**<br>
**ADMIN ENDPOINT**: Yes.<br>
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `UUID` -> The report's UUID.<br>
&nbsp; [**O**] `Reason` -> The new reason of the report (Often should contain proof).<br>
&nbsp; [**O**] `Severity` -> The new severity of the report.<br>
&nbsp; [**O**] `State` -> The new state of the report.<br>
**Example Request**:
```SQL
POST https://api.discordbans.com/updateReport

HEADERS:
  API=your_api_key

POST Params:
  UUID=3a308d62-9b68-4962-b00f-f6e3b0bf0fb5
  Reason=Testing the testuid
  Severity=HIGHEST
  State=APPROVED
```
**Example Response**:
```json
{
  "Id": "1",
  "UUID": "3a308d62-9b68-4962-b00f-f6e3b0bf0fb5",
  "Submitter": "119482224713269248",
  "Reported": "87166524837613568",
  "Reason": "Testing the testuid",
  "Admin": "145783251582189568",
  "State": "APPROVED",
  "Severity": "HIGHEST",
  "Type": "USER"
}
```