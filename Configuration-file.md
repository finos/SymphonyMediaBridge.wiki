Available configuration file (config.json) parameters with default values:

```
{   
    // The port used for the HTTP api on localhost
    "port": 8080,

    "logStdOut": true,
    "logLevel": "INFO",
    "logFile": "/tmp/smb.log",
    "defaultLastN": 5,

    "ice": {
        "enableIpv6": false,

        // Enable if SMB is running on AWS EC2, will automatically resolve the public IP of the instance
        "useAwsInfo": false,

        // Port used for bundled transports
        "singlePort": 10000,

        // Public IPs for srflx ICE candidate from SMB
        "publicIpv4": "",
        "publicIpv6": "",

        // Port range used for non-bundled transports
        "udpPortRangeLow": 10006,
        "udpPortRangeHigh": 26000,

        "tcp": {
            "enable": false,
            "port": 4443
        }
    }
}
```
 
The full config set can be found in https://github.com/finos/SymphonyMediaBridge/blob/master/config/Config.h
## IPv6
SMB supports IPv6 and will present IPv6 candidates in the SDP if configured. The local IPv6 addresses are automatically identified and since those are usually the same as the public IPv6, there is no need to configire publicIpv6.