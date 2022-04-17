# Performance
Performance depends on type of CPU and capacity of network infra structure. That means you cannot take any numbers presented here literally. The numbers are an indication and you may achieve more or less depending on your hardware and potentially other software competing for resources.
The SMB load depends on how many audio and video streams it has to handle. Each stream actually being forwarded to other recipients will cause decryption and encryption load as well as load for just receiveing and transmitting the packets over the NIC. 
As each meeting limits the number of forwarded audio and video streams, the load will increase linearly as you reached those 5-9 participants depending on the last-N for the meeting. Each person added will still only receive those N audio and video streams. A smaller meeting will be cheaper in terms of load and load grows exponentially until last-N participants and linearly from that point on. 
Load is also reduced significantly if few people send video.

## Benchmarks on 4-core Intel Xeon Cascade Lake
About **325** people could be supported in full audio video meetings in worst scenario where meetings are at least lastN+1 persons.
For 1-1 calls, SMB could support at least 400 people (200 calls).
If you reduce the number of video channels into the meeting the number of people supported grows. For audio only calls the capacity doubles at least.

For screen share sessions with audio only, the limit is around 500+ people if the meetings are larger. For many 1-1 call session with screensharing the inbound video load will put a limit at 500.