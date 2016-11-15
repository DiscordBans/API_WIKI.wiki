//TODO: Bla bla data types are..

## General Data Types
The following Data Types are used in both request and reply from and to the api.

### Severity:
**Description**: Severity is a field that represents the severity of a report, this field is assigned by an admin if the report gets to the approved state. When a report is created, this field is set to `NONE` and will _only_ be changed _if_ the report is approved.<br>
**Always Required**: No.<br>
**Possible Values**: `HIGHEST`, `HIGH`, `NORMAL`, `LOW` or `NONE`.

### State:
**Description**: The State field represents the current state of a report. When a report is created, this field is set to `WAITING`, indicating that the report is _WAITING_ for a review.<br>
**Always Required**: No.<br>
**Possible Values**: `APPROVED`, `WAITING` or `DENIED`.

### Type:
**Description**: The Type field represents the object type of the query and is mandatory on almost all endpoints. A type of GUILD represents a GUILD, indicating that the ID field sent is a GUILD and not a USER.<br>
**Always Required**: Yes. (On non-admin endpoints)<br>
**Possible Values**: `GUILD` or `USER`.

### Id:
**Description**: This field represents the ID of the user/guild you want to get information about. This is a DISCORD SNOWFLAKE ID of the user/guild.<br>
**Always Required**: Yes. (On non-admin endpoints)<br>
**Possible Values**: Discord Snowflake Id

## Reply Data Types
The following data types are only used on replies coming from the API.

### Warmth:
**Description**: This field represents the "Warmth" of a user/guild, which is generated based on the amount of **APPROVED** entries for that id.<br>
**Possible Values**: `0` to `9223372036854775807`. (This is an int).

### Banned:
**Description**: This field represents the current state of a user/guild and is assigned based on the **WARMTH** level of that id.<br>
**Possible Values**: `true` or `false`. (This is a boolean).

### Submitter:
**Description**: This field contains the user id of the person who created the report, 99% of the time this will be the id of the API-key owner. Reports made from the website will have this changed to the respective reporting user id. Please note that this field is hidden for non-admin keys and should only appear when you create or update a report.<br>
**Possible Values**: Discord Snowflake Id