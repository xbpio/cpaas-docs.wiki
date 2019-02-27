# B-Hive REST API

## API Schema

The API is only accessible over HTTPS from api.xbp.io. Requests can be sent as HTTP parameters or JSON objects. All the responses are in JSON.

All the dates are returned in ISO 8601 format:

```
YYYY-MM-DDTHH:MM:SSZ
```

## Parameters

Parameters can be sent either as `JSON` with Content-Type of `application/json` or simply `form data`.

**Form Data Example:**

```sh
curl -X POST https://api.xbp.io/v1/calls       \
     -u API_KEY:                            \
     -d from=110                            \
     -d to=360                              \
     -d display_number=14085558899          \
     -d display_name="Call: John Doe"
```

**JSON Example:**

```sh
curl -X POST https://api.xbp.io/v1/calls \
     -H "Content-type: application/json"    \
     -u API_KEY:                            \
     -d '
     {
        "from": "110",
        "to": "360",
        "display_number": "14085558899",
        "display_name": "Call: John Doe"
     }'
```

## Errors

B-Hive uses standard HTTP response codes to let the client know wether an API call succeeded or not.

In general, codes in the `2xx` range indicate success, codes in the `4xx` range indicate an error that resulted from the provided information (e.g. a required parameter), and codes in the `5xx` range indicate an error with B-Hive's servers.

**Successful API Call Example:**

```
HTTP/1.1 200 OK

{
  "id": 1304969,
  "url": "/voicemails/1304969",
  "duration": 3,
  "is_new": true,
  "from": {
    "type": "Phone",
    "number": "+14085550000"
  },
  "via_phone_number": {
    "number": "+14081234567",
    "url": "/phone_numbers/+14081234567"
  },
  "download_url": "/voicemails/1304969.mp3",
  "created_at": "2015-06-02T17:24:44Z"
}
```

**Unauthorized API Call:**

```
HTTP/1.1 401 Unauthorized

{
  "message": "Unauthorized"
}
```

**Invalid Parameters:**

```
HTTP/1.1 422 Unprocessable Entity

{
  "message":"Extension 110 not found"
}
```

## Authentication

You should generate **API** Key for your **Account** or **Location**. To generate an API Key please go to the account or location, click on Resources then click on API Keys.

If you generate an API Key under **account**, you can use the key to manage all resources from all locations. If you generate an API Key under a location, only the resource defined for that location are accessible. For instance, if you have extension 110 in Location A and extension 360 in Location B, you can't call ext 360 using the API key generated for Location A.

Currently we only support Basic Authentication and JWT Token.

**Basic Authentication:**

```
curl -u API_KEY: https://api.xbp.io
```

You only need to provide `API_KEY` as username, password can be blank. Please note for the purpose of testing with `cURL`, your should use `-u` flag to send basic authentication credentials. If you don't add a colon `:` after the `API_KEY` cURL will ask you for a password.


**JWT Bearer Authentication:**

```
curl -X GET --header 'Accept: application/json' --header 'Authorization: Bearer <jwt_token>' https://api.xbp.io/v1/people/1/webrtc
```

## VoIP Call APIs

### Make Outbound Calls

**Endpoint:** `POST /v1/calls`

**Request Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `from` | `string` | The originating local B-Hive extension, phone number, person or SIP Address |
| `to` | `string` | Can be any of the defined extensions in your PBX or phone number. If a 7 digits phone number is sent, B-Hive will use the defined area code from your SIP account as the area code. |
| `display_name` | `string` *optional* | When display name is set, the originator will see that name on the screen of his phone. For instance it can be helpful to have the name of the person you going to call to on the screen on your phone.|
| `display_number` | `string` *optional* | Same as `display_name`, the `display number` will be used as the Caller ID showing on the originated phone. Please note that `display_name` and `display_number` are not your Caller ID that the callee will see, this is only on your phone. The callee's Caller ID is automatically set from the extension's defined Caller ID. |

**Example Request:**

```sh
curl -X POST https://api.xbp.io/v1/calls \
     -u API_KEY:                            \
     -d from=110                            \
     -d to=18885551234                      \
     -d display_number=14085558899          \
     -d display_name="Calling: John Doe"
```

**Sample Response:**

```json
{
  "call_uuid": "c27853a7-0d34-447e-8c26-e4e046d9be1e",
  "message": "Call originated"
}
```

### Hangup Call

**Endpoint:** `DELETE /v1/calls/{call_uuid}`

**Example Request:**

```sh
curl -X DELETE https://api.xbp.io/v1/calls/c27853a7-0d34-447e-8c26-e4e046d9be1e \
     -u API_KEY:
```

### Transfer Call

**Endpoint:** `PUT /v1/calls/{call_uuid}`

**Request Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `destination` | `string` | A local extension or resource to transfer the call to. Call can also be transferred to `xml-call-flow` SIP URI |

**Example Request:**

```sh
curl -X PUT https://api.xbp.io/v1/calls/c27853a7-0d34-447e-8c26-e4e046d9be1e \
     -d destination="1005"
     -u API_KEY:
```

### List Conference Calls

**Endpoint:** `GET /v1/conferences/`

**Example Request:**

```sh
curl -X GET https://api.xbp.io/v1/conferences \
     -u API_KEY:
```

### End Conference Call

**Endpoint:** `DELETE /v1/conferences/{name}`

**Request Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `name` | `string` | Alpha numeric string (no spaces) |

**Example Request:**

```sh
curl -X DELETE https://api.xbp.io/v1/conferences/conference_001 \
     -u API_KEY:
```

### List Active Call(s)

**Endpoint:** `GET /v1/people/calls/active_calls/{call_uuid}`

*Note:* This endpoint requires the use of a personal JWT Token

**Request Parameters:**

| Name | Type | Description |
|------|------|-------------|
| `call_uuid` | `string` | Optional |

**Example Request:**

```sh
curl -X GET https://api.xbp.io/v1/people/calls/active_calls/abb240ea-8051-422a-b99c-270a9c818de9 \
     --header 'Accept: application/json' \
     --header 'Authorization: Bearer <jwt_token>'
```

### List Call History

**Endpoint:** `GET /v1/calls`

**Request Parameters:**

*none*

**Example Request:**

```sh
curl -X GET https://api.xbp.io/v1/calls \
     -u API_KEY:
```