**PATH**: `/users/{id}`<br/>
**METHOD**: `GET`<br/>
**Description**: Returns a user profile (with all info).<br/>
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
            "status": "TRUSTED",
            "timestamp": {
                "text": "2017-06-22 06:29:00.0",
                "millis": 1498080540000
            }
        }
    ],
    "id": 119482224713269248,
    "avatar": "https://cdn.discordapp.com/119482224713269248/c3d388d7fe60ed44f8ae7dfd3a06cbd3.png"
}
```
<br/><br/>
**PATH**: `/users/{id}/bans`<br/>
**METHOD**: `GET`<br/>
**Description**: Returns a ban history for a user.<br/>
```json
[
    {
        "guild": {
            "trusted": false,
            "name": "LewdBot-guild",
            "id": 141555945586163712
        },
        "reason": "Testing",
        "status": "TRUSTED",
        "timestamp": {
            "text": "2017-06-22 06:29:00.0",
            "millis": 1498080540000
        }
    }
]
```
<br/><br/>
**PATH**: `/users/{id}/names`<br/>
**METHOD**: `GET`<br/>
**Description**: Returns a name history for a user.<br/>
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