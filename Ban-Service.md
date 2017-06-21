# Ban Service
This page contains documentation for all endpoints under the `/bans` path.<br/><br/>
**Note**: All requests need a valid Token on the Authorization header. If you don't know how to get one, click [here]().

## GET - /bans/{id}
**Description**: Returns info for a ban.<br/>
**Request - Parameters**:
```
id - The Snowflake Id of the ban.
```
**Request - Body**: Empty.<br/>
**Response**:
```json
{}
```

## POST - /bans
**Description**: Registers a ban in the system.<br/>
**Request - Parameters**: Empty.<br/>
**Request - Body (`application/json`)**:
```json
{
    "reason": "Testing", 
    "user": {
        "id": "119482224713269248",
        "name": "LewdBot"
    },
    "guild": {
        "id": "141555945586163712",
        "name": "LewdBot-guild"
    }
}
```
**Response**:
```json
{
    "status": "OK"
}
```