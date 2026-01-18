## Incidents

### Denial of Service

This is the first incident we attempted. A simple batch script was written to repeatedly open a command prompt and ping our DNS server with a large data block. The script opened one prompt window per second, up to a total of 500. The pings would have to go through the router in order to reach the DNS server, as the attacking computer was outside of the local network. The router didn't allow this to happen though. We were able to see the ping requests coming in on the router's monitoring page, but the router simply started blocking the requests once they became too numerous. The DNS server and the rest of our network were completely unaffected.

### Distributed Denial of Service

After seeing that one attacking computer was unable to stop the router, we decided to try again with multiple attacking machines. The same script as before was deployed on six individual PCs and run on all of them simultaneously. The target was still our DNS server. Again, we could see the huge quantity of requests coming in to the router, but the router still just blocked them once there were too many. The DNS server was still completely unaffected. The attacking machines were all on the same network, so we may run this again but with the attacking computers coming from multiple networks.