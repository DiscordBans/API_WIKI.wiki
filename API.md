//TODO: Bla bla bla and how 2 get key

Temp testing key: `36e6cd13264d42189f58e7d147d8342b`. (Send a cookie called API with that as the value).
Will be changed to HEADER (API) later.

## Endpoints
Below a list of the endpoints, their descriptions, parameters and responses.

***

### /isBanned
**Description**: Main endpoint, will return a JSONObject pointing out if the user is globally banned.<br>
**Request Type**: **GET**<br>
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `Id` -> A Discord Id for the user or guild you want to look up.<br>
&nbsp; [**R**] `Type` -> The type of the id (Either `Guild` or `User`).<br>
**Example Request**:
```SQL
https://api.discordbans.com/isBanned?Id=87166524837613568&Type=User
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
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `Id` -> A Discord Id for the user or guild you want to look up.<br>
&nbsp; [**R**] `Type` -> The type of the id (Either `Guild` or `User`).<br>
&nbsp; [**O**] `State` -> The state of the report (Can be: `Approved`, `Waiting` or `Denied`)<br>
&nbsp; [**O**] `Severity` -> The severity it got (Can be: `Highest`, `High`, `Normal`, `Low` or `None`)<br>
**Example Request**:
```SQL
https://api.discordbans.com/getReports?Id=87166524837613568&Type=User&State=Approved&Severity=Highest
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
**Arguments**: [**R**] = Required | [**O**] = Optional<br>
&nbsp; [**R**] `Id` -> A Discord Id for the user or guild you want to look up.<br>
&nbsp; [**R**] `Type` -> The type of the id (Either `Guild` or `User`).<br>
&nbsp; [**R**] `Reason` -> The reason of the report (Often should contain proof).<br>
**Example Request**:
```SQL
https://api.discordbans.com/addReport

POST Params:
  Id=87166524837613568
  Type=User
  Reason=Testing
```
**Example Response**:
```json
{
  "uuid": "d963d033-2296-496a-91ff-263dde9ee629",
  "reported": "87166524837613568",
  "submitter": "87166524837613568",
  "reason": "Testing",
  "type": "USER",
  "state": "WAITING",
  "severity": "NONE"
}
```