Justin 'Sage' Tabios
14 Mar 2023
# Ops301: Read-02: Network scanning with NMAP

[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques)

A port scanner is a computer program that checks network ports for one of three possible statuses- *open, closed, or filtered.*



Attackers use port scanners to detect possible access points to infiltrate and identify what kinds of devices you are running on the network. 
## What is a port?

A port is a virtual location where networking communication starts sand ends. 


## What does a port scanner send to a port to check the current status?
A port scanner sends a TCP or UDP network packet and ask port about the status. 


## When a port scanner sends a request to connect, what are the three possible responses? Describe them.

1. Open, Accepted 'What can I do for you?'
2. Closed, Not Listening; 'Port is currently in use at this time'
3. Filtered, Dropped, Blocked; Silence (no response)




## What is the difference between TCP and UDP?

TCP = Transmission Control Protocol 

TCP sends each packet in order, complete with error checking, verification, and 3-way handshake to confirm each packet is successful. 

UDP: User Datagram Protocol 

List and describe the ports used for the following:


1. Telnet: TCP Port 23
2. SSH: TCP Port 22
3. DNS: UDP Port 53
4. SMTP: TCP Port 25
5. HTTP: TCP Port 80
6. HTTPS: TCP Port 443
7. RDP: TCP 3389
8. Ping: ICMP is a protocol, not a port! 