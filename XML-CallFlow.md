# XML CallFlow

## Configuration

XML CallFlow can be configured from B-Hive portal by going to **Account Settings -> Destinations -> Call Flow**

When configuring an XML CallFlow destination, an extension number can also be assigned to it. B-Hive supports two modes:

1. **Stored**: XML instructions can be stored on B-Hive and no HTTP request is made
2. **Remote**: B-Hive will send HTTP `GET` or `POST` requests depending on configuration to your endpoint and XML instructions can be served remotely.

## HTTP Request Parameters

| Parameter  | Description |
| ------------- | ------------- |
| `CallId` | **UUID** of the call. The `CallId` can be used with REST APIs to modify call states |
| `AccountId` | B-Hive account ID |
| `LocationId` | B-Hive location ID |
| `From` | Caller ID number |
| `CallerName` | Caller ID name |
| `To` | Destination number |
| `ApiVersion` | XML CallFlow version |
| `Direction` | Direction of call, `inbound` or `outbound` |

## XML CallFlow Verbs

Below are list of currently supported verbs.

### `<Redirect>`

The `<Redirect>` Verb is used to transfer the control of a call to a different URL, which then starts processing the new XML response. Any elements after `<Redirect>` will not be processed.

**`<Redirect>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| method | HTTP request method | GET,POST | POST |

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Redirect method="GET">http://example.org/play-sounds.xml</Redirect>
</Response>
```

### `<Play>`

The `<Play>` verb plays an audio file back to the caller. B-Hive retrieves the file from a URL that you provide.

You can provide remote http(s) files as well as B-Hive local sound files. To use your local sound files you must use `sound_file://<SOUND_FILE_ID>`. Local Sound files should be uploaded in the portal. B-Hive also supports Shout compatible streams.

**`<Play>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| loop | To loop a sound file | integer >= 0 | 0 |

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Play loop="3">https://s3.amazonaws.com/callflow/Venus-Isle.mp3</Play>
</Response>
```

### `<Dial>`

The <Dial> verb connects the current caller to another phone. If the called party picks up, the two parties are connected and can communicate until one hangs up. If the called party does not pick up, if a busy signal is received, or if the number doesn’t exist, the dial verb will finish.

When the dialed call ends, B-Hive makes a GET or POST request to the action URL if provided. Call flow will continue using the CallFlow received in response to that request.

**`<Dial>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| hangupOnStar | The `hangupOnStar` attribute lets the calling party hang up on the called party by pressing the `*` key on his phone. When two parties are connected using `<Dial>`, B-Hive blocks execution of further verbs until the caller or called party hangs up. This feature allows the calling party to hang up on the called party without having to hang up her phone and ending her CallFlow processing session. When the caller presses `*` B-Hive will hang up on the called party. If an `action` URL was provided, B-Hive submits `completed` as the `DialCallStatus` to the URL and processes the response. If no `action` was provided B-Hive will continue on to the next verb in the current CallFlow document. | true, false | false |
| timeout | The `timeout` attribute sets the limit in seconds that waits for the called party to answer the call. Basically, how long should B-Hive let the call ring before giving up and reporting `no-answer` as the `DialCallStatus`. | integer >= 0 | 30 seconds |
| `timeLimit` | The `timeLimit` attribute sets the maximum duration of the `<Dial>` in seconds. For example, by setting a time limit of 120 seconds `<Dial>` will hang up on the called party automatically two minutes into the phone call. By default, there is an infinit limit set on calls. | integer >= 0 | no limit |
| `record` | The `record` attribute lets you record both legs of a call within the associated `<Dial>` verb. When using `record-from-answer`, the recording will begin when a call is answered. When using `record-from-ringing`, the recording will begin when the ringing starts. In both cases, a `RecordingUrl` parameter will be sent to the action URL on the associated `<Dial>` verb. You must set an action URL to receive the `RecordingUrl`. | do-not-record, record-from-answer, record-from-ringing | do-not-record |
| `dialStrategy` | Dialing strategy | simultaneous, sequential | simultaneous |

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Dial hangupOnStar="true"
        timeout="45"
        timeLimit="180"
        record="record-from-answer">
    <Number>408-123-4567</Number>
  </Dial>
</Response>
```

### `<Number>`

The `<Dial>` verb’s `<Number>` noun specifies a phone number to dial. Using the noun’s attributes you can specify particular behaviors that B-Hive should apply when dialing the number.

If multiple `<Number>` nouns are provided B-Hive will simultaneously call all of them at once. The first call to pick up is connected to the current call and the rest are hung up.

**`<Number>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| `sendDigits` | Send `DTMF` once the call has been answered | 0-9, *, #, w and W | blank |

**Example**

Following example will dial **408-123-4567** then waits for half a second, then **110* is sent followed by one second wait and digit **9**. The `w` injects half a second delay and `W` will inject one second delay.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Dial>
    <Number sendDigits="w110W9">408-123-4567</Number>
  </Dial>
</Response>
```

### `<SIP>`

The `<Dial>` verb’s `<Sip>` noun lets you set up VoIP sessions by using SIP. With this feature, you can send a call to any SIP endpoint. Set up your CallFlow to use the `<Sip>` noun within the <Dial> verb whenever any of your XBP phone numbers are called.

**Example**

Following example will create a ring group on the fly and call all users Simultaneously.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Dial>
    <Sip>sip:alice@example.org</Sip>
    <Sip>sip:bob@example.org</Sip>
    <Sip>sip:eve@example.org</Sip>
  </Dial>
</Response>
```

### `<SIP>`

The `<Dial>` verb’s `<Sip>` noun lets you set up VoIP sessions by using SIP. With this feature, you can send a call to any SIP endpoint. Set up your CallFlow to use the `<Sip>` noun within the <Dial> verb whenever any of your XBP phone numbers are called.

**Example**

Following example will create a ring group on the fly and call all users Simultaneously.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Dial>
    <Sip>sip:alice@example.org</Sip>
    <Sip>sip:bob@example.org</Sip>
    <Sip>sip:eve@example.org</Sip>
  </Dial>
</Response>
```

### `<Extension>`

The `<Dial>` verb’s `<Extension>` noun lets you dial local XBP extensions such as peope, ring groups, contact center, etc.

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Dial>
    <Extension>100</Extension>
  </Dial>
</Response>
```

### `<Conference>`

The `<Dial>` verb’s `<Conference>` noun allows you to connect to a conference room. Much like how the noun allows you to connect to another phone number, the <Conference> noun allows you to connect to a named conference room and talk with the other callers who have also connected to that room.

The name of the room is up to you and is namespaced to your account. This means that any caller who joins ‘room1234’ via your account will end up in the same conference room, but callers connecting through different accounts would not. The maximum number of participants in a single XBP conference room is 40.

By default, XBP conference rooms enable a number of useful features used by business conference bridges:

* Conferences do not start until at least two participants join.
* While waiting, customizable background music is played.
* When participants join and leave, notification sounds are played to inform the other participants.
* You can configure or disable each of these features based on your particular needs.

**`<Conference>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| `muted` | Participant will be muted upon joining | true, false | false |
| `pin` | Conference pin number | any digits | no pin is set |
| `maxParticipants` | Max number of participants in a conference room | integer >= 2 | 40 |
| `record` | Record the conference | do-not-record, record-from-start | do-not-record |
| `musicOnHoldUrl`| Url to play music on hold. | URL, `broadvoice` (default system), `silence` | blank |
| `beep` | Play beep sound when members join or leave | true, false, onEnter, onExit | true |
| `eventCallbackUrl` | Callback URL to receive conference events | URL | blank |

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Dial>
    <Conference muted="true" record="record-from-start">Room-1234</Conference>
  </Dial>
</Response>
```

### `<Pause>`

The `<Pause>` verb waits silently for a specific number of seconds. If `<Pause>` is the first verb in a CallFlow document, XBP will wait the specified number of seconds before picking up the call.

**`<Pause>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| `length` | Seconds to pause | integer > 0 | 1 second |

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Play>https://s3.amazonaws.com/callflow/Venus-Isle.mp3</Play>
  <Pause length="2"/>
  <Play>sound_file://110</Play>
</Response>
```

### `<Hangup>`

The `<Hangup>` verb ends the call

**`<Hangup>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| attr | desc | values | default |

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say> Thank you for calling </Say>
  <Hangup/>
</Response>
```

### `<Say>`

The `<Say>` verb can be used to utilize speech to text engine.

**Example**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Say>Thank you for calling us.</Say>
</Response>
```

### `<Gather>`

The `<Gather>` verb can be used to gather **DTMF** digits.

**`<Gather>` Attributes**

| Attribute Name | Description | Allowed Values | Default Value |
|----------------|-------------|----------------|---------------|
| `action` | URL to send the DTMF digits to | URL |  |
| `method` | HTTP method | POST, GET | POST |
| `finishOnKey` | Termination key | digits, *, # | # |
| `numDigits` | Number of allowed digits | integer >= 1 | 128 |
| `timeout` | Max time to wait between digits received | integer >= 1 | 5 |

**Example**

```xml
<Response>
  <Gather action="https://example.org/gather">
    <Say>
      For sales please press 1, for support press 2.
    </Say>
  </Gather>
</Response>
```
