# WebRTC

## Configure SIP.js

SIP credentials can be retrived from REST APIs. B-Hives `WSS` endpoint is located at `wss://webrtc.xbp.io`

Sample WebRTC config for SIP.js:

```json
{
  "webrtc_config": {
    "wsServers": [
      "wss://webrtc.xbp.io"
    ],
    "domain": "example-domain.broadvoice.com",
    "uri": "alice.webrtc@example-domain.broadvoice.com",
    "authorizationUser": "alice.webrtc",
    "password": "6ed298e5f53gb0f5837d1c91ceac3652"
  }
}
```

## Standard Calling

Each account on B-Hive has a unique SIP domain. Calls should be made to valid `SIP URI`. Sample calls:

1. Call to an extension **100**: `sip:100@example-domain.broadvoice.com`
2. Call to a user using `User ID`: `sip:pr<USER_ID>@example-domain.broadvoice.com`
3. Call to a PSTN number: `sip:14085553344@example-domain.broadvoice.com`

## Initiate outbound calls as a conference

To initiate an outbound call as a conference, following custom SIP headers are needed:

1. `X-Conference: true` should be added to the SIP invite to make a conference room on the fly
2. `X-Conference-Callback-Url` when this header is present, B-Hive will send conference events to the given URL. For more info on event parameters please visit [here](address)

## Initiate outbound calls to XML CallFlow App

*More info on this section along with portal configuration screenshots will be available soon*

To send outbound calls to XML CallFlow, calls should be made to `sip:xml-call-flow@example-domain.broadvoice.com`

When calls are made to `xml-call-flow` **URI** you can optionally pass custom variables via **SIP Headers**. The custom headers should be prefixed with `X-CF-`. Custom variables are passed to your configured URL as parameters. Examples:

```
X-CF-AccountId: 123
X-CF-MyAppSessionId: 169d15a6-06a3-4bf7-b8b6-ca6fb357dadb
```

In the HTTP request you will receive `AccountId` and `MyAppSessionId` as parameters.
