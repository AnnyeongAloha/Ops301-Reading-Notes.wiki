# Readings: RADIUS Authentication
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

# Reading
# [Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

## Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

AAA is a standard-based framework used to control who is permitted oto use network resources(through authentication)., what they are authorized to do (through authroization), and capture the actions performed while accessing the network(through accounting). 

It is like an Access Control Point where certain people have access to base, what they are allowed to do on base, and what can be captured on camera through a network. 

## What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
If the ACS server fails to authenticate, Admin should mention using local database of device as backup, in the method list, to implement AAA. 
## What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
NAS sends authentication requests to the ACS server and the server takes the decision to allow the user to access network resources or not, according to credentials the user provides. 

# [RADIUS Concepts](https://wiki.freeradius.org/guide/Concepts)

What are the benefits of using RADIUS for authentication and authorization?
Client sends server a RADIUS authentication, client decides what's in the request. Client is 100% responsible for everything in the request. 
What is RADIUS and what does it stand for?
remote authentication dial-in user service. RADIUS is used as a AAA tool. 
Research: What encryption algorithms does RADIUS use?
2FA

RADIUS uses UDP Port 1812

TACACS- Terminal Access Controller Access-Control System: Originally created to control access to dial-up lines to APRANET.

TACACS+ uses TCP port 49