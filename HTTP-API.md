Configuring SMB is done through a HTTP api on localhost port 8080. The port number can be changed in the configuration file.
<a href=https://github.com/finos/SymphonyMediaBridge/tree/master/doc/READMEapi.md>API description</a>


==API doc has MOVED to link above==
## Allocate conference

<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Allocate a new conference resource, responds with conference id for the allocated resource.</p>
            <p>Normally, SMB will use a shared UDP port for all conferences that all clients connect to. It will then demultiplex using ICE ufrag and source IP:port. By setting global-port to false, conference will allocate its own port for the conference. All clients will connect to that port instead, for this conference. If global-port is not set, it will default to true.
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /conferences/</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "last-n": Integer,
    "global-port": Boolean <default true>
}
            </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
            <pre>
{
    "id": String
}
            </pre>
        </td>
    </tr>    
</table>

## Allocate endpoint

<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Allocate a new endpoint with endpoint id {endpointId} in the conference {conferenceId}. Responds with information used to construct an SDP offer.</p>
<p>The idleTimeout is optional timeout in seconds. If no packets have been received during this period, the endpoint will be removed.</p>
<p>Relay-type is how SMB will relay the incoming packets. For audio it may be mixed into 1 ssrc. It may be forwarded from the sender by preserving the original ssrc (forwarder). The preferred mode is ssrc-rewrite. SMB will then relay the packets by mapping the ssrcs to a fixed set of outbound ssrcs. This allows fewer ssrcs to be negotiated and will cause fewer streams to be forwarded. It also prevents re-negotiations that would otherwise happen when people join and leave the conference as ssrcs would be added and removed at that time. Clients are also likely to be limited in how many audio sinks and video sinks they can handle. With ssrc-rewrite the conference can be very large.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /conferences/{conferenceId}/{endpointId}</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "action": "allocate",
    "bundle-transport": {
      "ice-controlling": Boolean,
      "ice": Boolean,
      "dtls": Boolean
    },
    "audio": {
      "relay-type": ["forwarder | mixed | ssrc-rewrite"]
    },
    "video": {
      "relay-type": "forwarder | ssrc-rewrite"
    },
    "data": {
    },
    "idleTimeout": <90>
}
            </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
            <pre>
{
    "bundle-transport": {
        "dtls": {
            "setup": "actpass",
            "type": "sha-256",
            "hash": String
        },
        "ice": {
            "ufrag": String,
            "pwd": String,
            "candidates": [
                {
                    "foundation": String,
                    "component": Integer,
                    "protocol": String,
                    "priority": Long,
                    "ip": String,
                    "port": Integer,
                    "type": String,
                    "generation": Integer,
                    "network": Integer
                }
            ]
        }
    },
    "audio": {
        "payload-type": {
            "id": 111,
            "parameters": {
                "minptime": "10",
                "useinbandfec": "1"
            },
            "rtcp-fbs": [],
            "name": "opus",
            "clockrate": 48000,
            "channels": 2
        },
        "ssrcs": [
      Integer
        ],
        "rtp-hdrexts": [
            {
                "id": 1,
                "uri": "urn:ietf:params:rtp-hdrext:ssrc-audio-level"
            },
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            }
        ]
    },
    "video": {
        "payload-types": [
            {
                "id": 100,
                "parameters": {},
                "rtcp-fbs": [
                    {
                        "type": "goog-remb"
                    },
                    {
                        "type": "nack"
                    },
                    {
                        "type": "nack",
                        "subtype": "pli"
                    }
                ],
                "name": "VP8",
                "clockrate": 90000
            },
            {
                "id": 96,
                "parameters": {
                    "apt": "100"
                },
                "rtcp-fbs": [],
                "name": "rtx",
                "clockrate": 90000
            }
        ],
        "streams": [
            {
                "sources": [
                    {
                        "main": Integer,
                        "feedback": Integer
                    }
                ],
                "id": "Nuxr31v1qPvNIGkNDBvEar2FX298cQHO6jmi",
                "content": "video|slides|local"
            }
        ],
        "rtp-hdrexts": [
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            },
            {
                "id": 4,
                "uri": "urn:ietf:params:rtp-hdrext:sdes:rtp-stream-id"
            }
        ]
    },
    "data": {
        "port": 5000
    }
}

            </pre>
        </td>
    </tr>    
</table>

## Configure endpoint

<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Configure endpoint id {endpointId} in the conference {conferenceId} based on information from the initial SDP answer from the endpoint.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /conferences/{conferenceId}/{endpointId}</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "action": "configure",
    "bundle-transport": {
        "dtls": {
            "setup": ["active | passive"],
            "type": String,
            "hash": String
        },
        "ice": {
            "ufrag": String,
            "pwd": String,
            "candidates": [
                {
                    "foundation": String,
                    "component": Integer,
                    "protocol": String,
                    "priority": Long,
                    "ip": String,
                    "port": Integer,
                    "type": String,
                    "generation": Integer,
                    "network": Integer
                }
            ]
        }
    },
    "audio": {
        "payload-type": {
            "id": 111,
            "parameters": {
                "minptime": "10",
                "useinbandfec": "1"
            },
            "rtcp-fbs": [],
            "name": "opus",
            "clockrate": 48000,
            "channels": 2
        },
        "ssrcs": [
            Integer
        ],
        "rtp-hdrexts": [
            {
                "id": 1,
                "uri": "urn:ietf:params:rtp-hdrext:ssrc-audio-level"
            },
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            }
        ]
    },
    "video": {
        "payload-types": [
            {
                "id": 100,
                "parameters": {},
                "rtcp-fbs": [
                    {
                        "type": "goog-remb"
                    },
                    {
                        "type": "nack"
                    },
                    {
                        "type": "nack",
                        "subtype": "pli"
                    }
                ],
                "name": "VP8",
                "clockrate": 90000
            },
            {
                "id": 96,
                "parameters": {
                    "apt": "100"
                },
                "rtcp-fbs": [],
                "name": "rtx",
                "clockrate": 90000
            }
        ],
         "streams": [
            {
                "sources": [
                    {
                        "main": 1234,
                        "feedback": 4321
                    }
                ],
                "id": "Nuxr31v1qPvNIGkNDBvEar2FX298cQHO6jmi",
                "content": "video|slides|local"
            }
        ],
        "rtp-hdrexts": [
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            },
            {
                "id": 4,
                "uri": "urn:ietf:params:rtp-hdrext:sdes:rtp-stream-id"
            }
        ]
    },
    "data": {
        "port": 5000
    },
    "neighbours":{
        "groups":["group1","12345"]
    }           
} </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
        </td>
    </tr>    
</table>

## Reconfigure endpoint

<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Reconfigure endpoint id {endpointId} in the conference {conferenceId} adding or removing ssrcs sent from that endpoint.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /conferences/{conferenceId}/{endpointId}</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "action": "reconfigure",
    "audio": {
        "ssrcs": [
            String
        ]
    },
    "video": {
         "streams": [
            {
                "sources": [
                    {
                        "main": 1234,
                        "feedback": 4321
                    }
                ],
                "id": "Nuxr31v1qPvNIGkNDBvEar2FX298cQHO6jmi",
                "content": "video|slides|local"
            }
        ],
    }
}
            </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
        </td>
    </tr>    
</table>

## Expire endpoint
Preferrably, post a DELETE request for the end point id.

<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Delete an endpoint id {endpointId} in the conference {conferenceId}.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>DELETE /conferences/{conferenceId}/{endpointId}</p>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
        </td>
    </tr>    
</table>
or use POST expire
<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Delete an endpoint id {endpointId} in the conference {conferenceId}.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /conferences/{conferenceId}/{endpointId}</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "action": "expire"
}
            </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
        </td>
    </tr>    
</table>


## Allocate barbell leg (DRAFT)
A 2-way barbell leg can be setup between two SMBs. This can be used to create larger conference or multi location conference to facilitate lower delay on average. There is an allocation step, and a configuration step in the same manner as for channels.
There is a small difference between endpoint allocation when it comes to video. An endpoint will only receive a selected video stream per participant and an rtc feedback stream in addition to that. The barbell endpoint can receive multicast and RTX for the participants. The dominant speaker may send low, medium and high res video streams. The others may send medium and low resolution to allow the receiving SMB to select lower resolution in case the clients' downlinks are limited.


<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Allocate a {barbell port} in the conference {conferenceId}.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /barbell/{conferenceId}/{barbellId}</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "action": "allocate",
    "bundle-transport": {
      "ice-controlling": Boolean
    }
}
            </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>200 OK<pre>
{
    "bundle-transport": {
        "dtls": {
            "setup": "actpass",
            "type": "sha-256",
            "hash": String
        },
        "ice": {
            "ufrag": String,
            "pwd": String,
            "candidates": [
                {
                    "foundation": String,
                    "component": Integer,
                    "protocol": String,
                    "priority": Long,
                    "ip": String,
                    "port": Integer,
                    "type": String,
                    "generation": Integer,
                    "network": Integer
                }
            ]
        }
    },
    "audio": {
        "payload-type": {
            "id": 111,
            "parameters": {
                "minptime": "10",
                "useinbandfec": "1"
            },
            "rtcp-fbs": [],
            "name": "opus",
            "clockrate": 48000,
            "channels": 2
        },
        "ssrcs": [
      Integer
        ],
        "rtp-hdrexts": [
            {
                "id": 1,
                "uri": "urn:ietf:params:rtp-hdrext:ssrc-audio-level"
            },
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            }
        ]
    },
    "video": {
        "payload-types": [
            {
                "id": 100,
                "parameters": {},
                "rtcp-fbs": [
                    {
                        "type": "goog-remb"
                    },
                    {
                        "type": "nack"
                    },
                    {
                        "type": "nack",
                        "subtype": "pli"
                    }
                ],
                "name": "VP8",
                "clockrate": 90000
            },
            {
                "id": 96,
                "parameters": {
                    "apt": "100"
                },
                "rtcp-fbs": [],
                "name": "rtx",
                "clockrate": 90000
            }
        ],
        "streams": [
            {
                "sources": [
                    {
                        "main": 1234,
                        "feedback": 4321
                    }
                ],
                "id": "Nuxr31v1qPvNIGkNDBvEar2FX298cQHO6jmi",
                "content": "video|slides|local"
            }
        ],
        "rtp-hdrexts": [
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            },
            {
                "id": 4,
                "uri": "urn:ietf:params:rtp-hdrext:sdes:rtp-stream-id"
            }
        ]
    },
    "data": {
        "port": 5000
    }
}

</pre></table>

## Remove Barbell
<table>
 <tr>
        <td>Description</td>
        <td>
            <p>Remove {barbellId} from the conference {conferenceId}.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>DELETE /barbell/{conferenceId}/{barbellId}</p>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>200 OK</td>
    </tr>
</table>

## Configure barbell

<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Configure barbell {barbellId} in the conference {conferenceId} based on information from the initial SDP answer from the barbell allocation.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>POST /barbell/{conferenceId}/{barbellId}</p>
        </td>
    </tr>
    <tr>
        <td>Request body</td>
        <td>
            <pre>
{
    "action": "configure",
    "bundle-transport": {
        "dtls": {
            "setup": ["active | passive"],
            "type": String,
            "hash": String
        },
        "ice": {
            "ufrag": String,
            "pwd": String,
            "candidates": [
                {
                    "foundation": String,
                    "component": Integer,
                    "protocol": String,
                    "priority": Long,
                    "ip": String,
                    "port": Integer,
                    "type": String,
                    "generation": Integer,
                    "network": Integer
                }
            ]
        }
    },
    "audio": {
        "payload-type": {
            "id": 111,
            "parameters": {
                "minptime": "10",
                "useinbandfec": "1"
            },
            "rtcp-fbs": [],
            "name": "opus",
            "clockrate": 48000,
            "channels": 2
        },
        "ssrcs": [
            Integer
        ],
        "rtp-hdrexts": [
            {
                "id": 1,
                "uri": "urn:ietf:params:rtp-hdrext:ssrc-audio-level"
            },
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            }
        ]
    },
    "video": {
        "payload-types": [
            {
                "id": 100,
                "parameters": {},
                "rtcp-fbs": [
                    {
                        "type": "goog-remb"
                    },
                    {
                        "type": "nack"
                    },
                    {
                        "type": "nack",
                        "subtype": "pli"
                    }
                ],
                "name": "VP8",
                "clockrate": 90000
            },
            {
                "id": 96,
                "parameters": {
                    "apt": "100"
                },
                "rtcp-fbs": [],
                "name": "rtx",
                "clockrate": 90000
            }
        ],
        "streams": [
            {
                "sources": [
                    {
                        "main": 1234,
                        "feedback": 4321
                    }
                ],
                "id": "Nuxr31v1qPvNIGkNDBvEar2FX298cQHO6jmi",
                "content": "video|slides|local"
            }
        ],
        "rtp-hdrexts": [
            {
                "id": 3,
                "uri": "http://www.webrtc.org/experiments/rtp-hdrext/abs-send-time"
            },
            {
                "id": 4,
                "uri": "urn:ietf:params:rtp-hdrext:sdes:rtp-stream-id"
            }
        ]
    },
    "data": {
        "port": 5000
    }
}            </pre>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
        </td>
    </tr>    
</table>

## Get Conference Info
### Get Conference List
You can use the following url to get a json array of currently instantiated conferenceIds.
<table><tr><td>Resource</td><td>GET /conferences</td></tr>
<tr><td>Response</td><td><pre>
["9465082961911005170","9465082961917344970"]
</pre></td></tr>
</table>

### Get Users List
Use this URL to retrieve a full list of conference ids and user ids in all conferences.
<table>
<tr><td>Resource</td><td>GET /conferences?brief</td></tr>
<tr><td>Response</td><td>
<pre>
[
   {
      "id": "9465082961911005170",
      "usercount": 3,
      "users": [
         "fc2bdae4-d490-5613-6055-00009dbc0e97",
         "af3928b1-bfd5-3f7a-7e57-000011448e16",
         "296098e6-f455-978b-283a-0000e806f078"
      ]
   }
]
</pre>
</td></tr></table>

### Get Detailed info
<table>
    <tr>
        <td>Description</td>
        <td>
            <p>Retrieves the list of participants' endpoints in the conference {conferenceId}. Responds with basic information for each endpoint, such as: presense of audio and video streams, "Active Speaker" flag, use of recording, whether bundled transport is in use, ICE and DTLS status.</p>
        </td>
    </tr>
    <tr>
        <td>Resource</td>
        <td>
            <p>GET /conferences/{conferenceId}</p>
        </td>
    </tr>
    <tr>
        <td>Response</td>
        <td>
            200 OK
            <pre>
[
    {
        "dtlsState": string <DTLS State>,
        "iceState": string <ICE State>,
        "id": string <Endpoint ID>,
        "isActiveTalker": bool,
        "isDominantSpeaker": bool,
        "ActiveTalker": optional, present only when 'isActiveTalker' is 'true'
        {
            "noiseLevel": integer <Noise Level in dB>
            "ptt": bool <is Push-To-Talk pressed>
            "score": integer <signal level in dB, discounted with time>
        }
    },
    {
        ...
    },
    ...
]
            </pre>
        </td>
    </tr>
    <tr>
        <td>DTLS States</td>
        <td>
            <pre>
- "IDLE"
- "READY"
- "CONNECTING"
- "CONNECTED"
- "FAILED"
            </pre>
        </td>
    </tr>
    <tr>
        <td>ICE States</td>
        <td>
            <pre>
- "IDLE"
- "GATHERING"
- "READY"
- "CONNECTING"
- "CONNECTED"
- "FAILED"
            </pre>
        </td>
    </tr>
</table>
</table>

## ICE probe endpoint
ICE can be used to assess RTT to a mediabridge. For this purpose, there is a static ICE endpoint that can be used to measure RTT but cannot be used to establish media session. Use the following endpoint to get the info needed to setup such an ICE connection.
<table>
<tr><td>Resource</td><td>GET /ice-candidates</td></tr>

<tr><td>Response</td>
<td><pre>
{
    "candidates": [
        {
            "component": 1,
            "foundation": "870038700640",
            "generation": 0,
            "ip": "10.0.1.90",
            "network": 1,
            "port": 10000,
            "priority": 142541055,
            "protocol": "udp",
            "type": "host"
        },
        {
            "component": 1,
            "foundation": "535128690992",
            "generation": 0,
            "ip": "82.29.139.91",
            "network": 1,
            "port": 10000,
            "priority": 142540799,
            "protocol": "udp",
            "type": "srflx"
        }
    ],
    "pwd": "QKvUzTxXHaa4RqzS0QBLFGoJ",
    "ufrag": "y2uBVS3RATC4Sd"
}
</pre></td>
</tr>
</table>