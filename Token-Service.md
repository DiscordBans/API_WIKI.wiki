This page contains documentation for all endpoints under the `/token` path.<br/><br/>
**Note**: All requests need a valid Token on the Authorization header. If you don't know how to get one, click [here]().<br/>

**Current Endpoints**:

| Path           | Method | Service Description                             |
|----------------|--------|-------------------------------------------------|
| /token         | POST   | Creates a new Token or resets a specified token |
| /token/{token} | GET    | Gets information about a specified token        |

## POST - /token
**Description**: Creates a new Token or resets a specified token (Generates new)<br/>
**Request - Parameters**: Empty.<br/>
**Request - Body (`application/json`)**:
```json
{
    "owner": 87166524837613568,
    "bot": 119482224713269248
}
```
**Response**:
```json
{
    "token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

## GET - /token/{token}
**Description**: Gets information about a specified token<br/>
**Request - Parameters**:
```
token - The token you want to get info about.
```
**Request - Body**: Empty.<br/>
**Response**:
```json
{
    "owner": 87166524837613568,
    "trusted": true,
    "bot": 119482224713269248,
    "admin": true
}
```