# Overview

The two main resources that can be allocated on SMB are conferences and endpoints. A conference consists of a group of endpoints (clients) that will forward media to the conference and receive media from the conference. Empty conferences will be removed automatically after a certain timeout. Endpoints can be removed explicity or be deleted after a certain time of inactivity.

SMB is typically used in conjunction with a conference signalling server. The signalling server will be responsible for SMB resource allocation and configuration. Clients only communicate with SMB directly by sending and receiving media. Configuration of SMB should be done by the signalling server only.

When setting up a new conference with the first client, the flow of operations on SMB is typically

1. Allocate a conference.

2. Allocate an endpoint for the client. SMB responds with transport information that can be used to create and SDP offer to the client.

3. Configure the endpoint using information from the clients SDP answer.

The conferencing system (signalling server + SMB) is typically always the one sending the initial SDP offer.

After setup, a client can reconfigure its endpoint (enabling or disabling audio or video).