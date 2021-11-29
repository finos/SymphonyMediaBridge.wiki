# Usage overview

## Allocating and configuring resources

Allocating and configuring resources on Symphony Media Bridge (SMB) is done through a HTTP api on localhost port 8080. The port used is configurable.

The two main resources that can be allocated on SMB are conferences and endpoints. A conference consists of a group of endpoints (clients) that will forward media to the conference and receive media from the conference. Empty conferences will be removed automatically after a certain timeout. Endpoints can be removed explicitly or be deleted after a certain time of inactivity.

SMB is typically used in conjunction with a conference signalling server. The signalling server will be responsible for SMB resource allocation and configuration. Clients only communicate with SMB directly by sending and receiving media. Configuration of SMB should be done by the signalling server only.

When setting up a new conference with the first client, the flow of operations on SMB is typically

1. Allocate a conference.

2. Allocate an endpoint for the client. SMB responds with transport information that can be used to create and SDP offer to the client.

3. Configure the endpoint using information from the clients SDP answer.

The conferencing system (signalling server + SMB) is typically always the one sending the initial SDP offer.

After setup, a client can reconfigure its endpoint (enabling or disabling audio or video).

## Data channel communication

When media is flowing between a client and an SMB endpoint, the client and SMB can can communicate using data channel messages. Data channel messages are sent in a JSON format. The different types of messages are:

### LastN (sent from SMB to a client)

An array of endpoint ids, notifying the client about the endpoint ids of the video streams currently being forwarded.

### DominantSpeaker (sent from SMB to a client)

The endpoint id of the audio stream currently considered as the most dominant speaker.

### PinnedEndpointsChanged (sent from a client to SMB)

Used to communicate which video stream endpoint id the client wants to "pin". Pinning means the video stream for that endpoint id will be forwarded as high quality when simulcast is used.

## Video Simulcast

SMB supports incoming Simulcast video streams from clients. The highest available quality layer will be forwarded for the pinned endpoint, and the lowest quality layer will be forwarded for all other endpoints. Currently only Simulcast with locally modified SDP and a SIM SSRC group is supported (SDP munging).

# Table of contents

1. [HTTP API](https://github.com/finos/SymphonyMediaBridge/wiki/Api)
    1. [Allocating a conference](https://github.com/finos/SymphonyMediaBridge/wiki/Api#allocating-a-conference)
    2. [Endpoints](https://github.com/finos/SymphonyMediaBridge/wiki/Api#endpoints)
        1. [Allocating](https://github.com/finos/SymphonyMediaBridge/wiki/Api#allocating)
        2. [Configuring](https://github.com/finos/SymphonyMediaBridge/wiki/Api#configuring)
        3. [Reconfiguring](https://github.com/finos/SymphonyMediaBridge/wiki/Api#reconfiguring)
        4. [Expiring](https://github.com/finos/SymphonyMediaBridge/wiki/Api#expiring)
2. Data channel messages
3. Usage examples
4. Known limitations


