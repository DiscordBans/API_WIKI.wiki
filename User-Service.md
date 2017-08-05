This page contains documentation for all endpoints under the `/users` path.<br/><br/>
**Note**: All requests need a valid Token on the Authorization header. If you don't know how to get one, click [here]().<br/>

**Current Endpoints**:

| Path        | Method | Service Description                                                |
|-------------|--------|--------------------------------------------------------------------|
| /users/{id} | GET    | Returns a user profile (with all known information for this user). |
| /users/{id}/bans       | GET | Returns a ban history for the specified user.|
| /users/{id}/names | GET | Returns a name history for the specified user. |

## GET - /users/{id}
**Description**: Returns a user profile (with all known information for this user).<br/>
**Request - Parameters**:
```
id - The Snowflake Id of the user.
```
**Request - Body**: Empty.<br/>
**Response**:
```json
{
    "heat": 10,
    "names": [
        {
            "name": "LewdBot",
            "time": {
                "text": "2017-06-22 07:04:53.0",
                "millis": 1498082693000
            }
        }
    ],
    "name": "LewdBot",
    "bans": [
        {
            "guild": {
                "trusted": false,
                "name": "LewdBot-guild",
                "id": 141555945586163712
            },
            "reason": "Testing",
            "admin": 250758034551341056,
            "status": "TRUSTED",
            "timestamp": {
                "text": "2017-08-05 12:25:59.0",
                "millis": 1501950359000
            }
        }
    ],
    "id": 119482224713269248,
    "avatar": "https://cdn.discordapp.com/119482224713269248/c3d388d7fe60ed44f8ae7dfd3a06cbd3.png"
}
```

## GET - /users/{id}/bans
**Description**: Returns a ban history for the specified user.<br/>
**Request - Parameters**:
```
id - The Snowflake Id of the user.
```
**Request - Body**: Empty.<br/>
**Response**:
```json
[
    {
        "guild": {
            "trusted": false,
            "name": "LewdBot-guild",
            "id": 141555945586163712
        },
        "reason": "Testing",
        "admin": 250758034551341056,
        "status": "TRUSTED",
        "timestamp": {
            "text": "2017-08-05 12:25:59.0",
            "millis": 1501950359000
        }
    }
]
```

## GET - /users/{id}/names
**Description**: Returns a name history for the specified user.<br/>
**Request - Parameters**:
```
id - The Snowflake Id of the user.
```
**Request - Body**: Empty.<br/>
**Response**:
```json
[
    {
        "name": "LewdBot",
        "time": {
            "text": "2017-06-22 07:04:53.0",
            "millis": 1498082693000
        }
    }
]
```