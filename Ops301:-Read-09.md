### Justin 'Sage' Tabios
### 23 Mar 2023
# Readings: Traffic Mirroring
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

Reading
[How to capture network traffic? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

## What are the differences between SPAN and TAP?
SPAN = port mirroring.
SPAN; roving analysis, is a method of monitoring netowrk traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) port(s) (or VLANS) of a switch to another port where the analysis device is connected. 
Port mirroring can be managed locally or remotely.  


TAP = Terminal Access Point 
TAP is a hardware device which can passively capture traffic on a network. 
Used to monitor traffic between two points in the network. 
***If network between two points consists of a physical cable, network TAP may be best way to capture traffic.***
Network TAP has 3 ports; an A port, B port, and a monitor port. 
## What types of network devices can support network traffic mirroring?
Switches, repeaters

## How can network traffic mirroring be used for network security?
Non-obtrusive, not detectable, passes through traffic if tap stops working or loses power. 
capturing traffic on several ports at once 

## Are there any legal or ethical considerations when using network traffic mirroring?
Yes because although using TAP is non-obtrusive and not detectable on the network, it doesn't give you proper authorization to do such a thing. 