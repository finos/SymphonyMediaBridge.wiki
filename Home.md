## Pivotal features
SMB performs a number of expected and necessary tasks of an SFU and to some extent MCU. But there are a few things that deserve some attention.
* Hybrid meetings with both SFU and MCU participants
* Very large meeting support without reconfiguring clients repeatedly.
* Accurate, efficient and reliable bandwidth estimation for client uplinks to serve people working on limited networks.
* Fairly clever client downlink bandwith estimation that is used to control meeting video and screen share quality enabling people at lower bandwidth to participate in the meeting.
* Highly efficient internal load balancing using a few wait-free concurrent data structures.
* Neighbour support where participants in same acoustic group will not hear each other. Avoids acoustic double talk.
* SFU clustering with inter-meeting connections to create larger meetings, region based meetings, lower latency on average.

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

When media is flowing between a client and an SMB endpoint, the client and SMB can communicate using data channel messages. Data channel messages are sent in a JSON format. The different types of messages are:

### LastN (sent from SMB to a client)

An array of endpoint ids, notifying the client about the endpoint ids of the video streams currently being forwarded.

### DominantSpeaker (sent from SMB to a client)

The endpoint id of the audio stream currently considered as the most dominant speaker.

### PinnedEndpointsChanged (sent from a client to SMB)

### EndpointMessage (sent from client to one or all clients)
SMB can forward data channel messages from clients, and also broadcast message from a client. This is used to support intra-conference messaging.

Used to communicate which video stream endpoint id the client wants to "pin". Pinning means the video stream for that endpoint id will be forwarded as high quality when simulcast is used.

## Video Simulcast

SMB supports incoming Simulcast video streams from clients. The highest available quality layer will be forwarded for the pinned endpoint, and the lowest quality layer will be forwarded for all other endpoints. Currently only Simulcast with locally modified SDP and a SIM SSRC group is supported (SDP munging).


