These should be tested prior to any release to make sure everything is functional:

# Basic smoke checks:

- Start PTO without CLI arguments
 - Should start up on 127.0.0.1:8001 without problem
- Start PTO with a missing SSL cert
 - Should complain about the missing cert and refuse to start
- Start PTO with a cert, but missing key
 - Should complain about the missing key and refuse to start
- Start PTO with a bad SSL cert
 - Should complain about the bad cert and refuse to start
- Start PTO without working DNS
 - Should complain about an inability to look up SRV records, but still start
- Start PTO without SRV records
 - Should complain about an inability to look up SRV records, but still start
- Start PTO with a URL that points to a 404
 - Should complain that the url doesn't exist
- Start PTO with a URL that points to 301/other redirect
 - Should start and run normally

# Usability checks

The following assume that PTO is pointed at a working matrix API.
- Try to login with a valid username/password
 - Should succeed
- Try to login to a user with existing room
 - Should succeed and join the room on connect, and play back some backlog
- Try to send a message to a room through PTO
 - Should succeed
- Try to send a message to a room outside of PTO
 - PTO should relay it to the IRC client
- Try to join a room outside of PTO
 - PTO should join the IRC client to that room
- Someone joins the room
 - PTO should render this as an IRC JOIN
- Someone leaves the room
 - PTO should render this as an IRC PART
- Try to change the topic outside of PTO
 - PTO should relay this to the IRC client