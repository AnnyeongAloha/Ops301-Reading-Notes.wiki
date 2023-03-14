Ops301: Reading 01

Justin 'Sage' Tabios
12 Mar 2023

https://www.geeksforgeeks.org/layers-of-osi-model/

Readings: Network Traffic Analysis with Wireshark
Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.

Reading
Layers of OSI Model




Videos
Understanding the OSI Model
Data Communication
Packet, routers, and reliability

# Layers of OSI Model
## What does “OSI” stand for?
## OSI: **Open Systems Interconnection**:

 Developed by **International Organization for Standardization** in 1984. 

 - 7 layer architecture that work collaboratively to transmit the data from one person to another.

![Alt text](https://media.geeksforgeeks.org/wp-content/uploads/computer-network-osi-model-layers.png)


### List the 7 layers of the OSI model and what each one is responsible for.

## **1. Physical Layer (Layer1):**

* Lowest layer 
* Contains information in form of bits
* 


Role: 

Actual physical connection between devices.

Transmitting individual bits from one node to next. 

**When receiving data; this layer will get the signial received and convert it into 0s and 1s and send them to the Data Link Layer.

#### Functions of Physical layer:
1. **Bit synchronization:** provides sync. of bits by providing a clock. Clock controls both sender and receiver providing sync. at bit level. 
2. **Bit rate control:** Defines transmission rate. the number of bits sent per second. 
3. **Physical topologies:** specifies the way in which the different, devices/nodes are arranged in a network. (i.e bus, star, or mesh)
4. **Transmission mode:** Defines the way in which data flows between two connected devices. 

Various transmission modes possible: 
* Simplex
* half-duplex
* full-duplex

***Hub, Repeater, Modem, Cables are Physical Layer devices.***
Hub: older
Switch:newer; replace the Hub with a switch. 

### Which layers are the “hardware layers”? What does that mean?

***Network Layer, Data Link Layer, and Physical Layer are also known as Lower Layers or Hardware Layers.***

## **2. Data Link Layer (DLL) (Layer2):**

Responsible for node-to-node delivery of the message. 

Main function is to make sure data transfer is error-free from one node to another, over the physical layer. 

Responsibility of DLL to transmit it to the Host using its MAC address. 

Data Link Layer divided in two sublayers: 
1. Logical Link Control (LLC)
2. Media Access Control (MAC)

Packet received from Network Layer is further divided into frames depending on frame size of NIC (Network Interface Card) 

DLL encapulates Sender and Receiver's MAC address in the header. 

Receiver's MAC address obtained by placing an ARP (Address Resolution Protocol) request onto wire: 
" Who has that IP address?" &
the destination host will reply with its MAC address. 

### Functions of DLL: 
1. **Framing:** Provides a way for sender to transmit a set of bits that a meaningful to the receiver. Can be accomplished by attaching special bit patterns to the beginning ang end of frame. 
2. **Physical addressing:** DLL adds MAC address of sender and receiver in the header of each frame. 
3. **Error control:** Detects and retransmits damaged or lost frames.
4. **Flow control:** Data rate must be constant on both sides else the data may get corruped; flow control coordinates the amount of data that can be sent before receving acknowledgement. 
5. **Access control:** When single communication channel is shared by multiple devices, MAC sub-layer of DLL help determine which device has control over the channel at a given time. 

 ***Packet in Data Link layer is referred to as Frame.*** 


 ***Data Link layer is handled by the NIC (Network Interface Card) and device drivers of host machines.***



 ***Switch & Bridge, are Data Link Layer devices.***

 # Network Layer (Layer3)
Logical paths between systems
Routing
Packet sequencing
Devices: Firewalls, routers, switches (layer2 vs. layer3(VLANS))

 # Transport Layer (Layer4)
End-to-end delivery of a complete message. 
Protocol: 
TCP: Transmission Access Control; connection based. 
Confirmation things are received on the other end. 
UDP: User Datagram Control; connectionless, just sending out information. Used in VOIP(VoiceOverIP)
Packets don't matter

Which layers are the “software layers”? What does that mean?

 # Sesion Layer (Layer5)
-Established and manages sessions between applications
-Authentication
***Session: Communication channel between devices (i.e. SSH, RDP)***
 # Presentation Layer (Layer6)
Getting data into a usable form:
- encryption
- compression (zipfiles)
- ASCII ()
- jpeg, gif

End Point Devices:
- PCs
- Phones
- Printers 
 # Application Layer (Layer7)
Human computer interface
- HTTP(s)
- FTP
- POP
- DNS 


# [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it) 

What is Wireshark?
Wireshark is a network protocol analyzer or an application that captures packets from a network connection; such as from your computer to your home office or the internet. 

What is a packet?
A given name to a discrete unit of data in a typical Ethernet network.


What 3 high-level things does Wireshark accomplish?
1. Packet Capture: Wireshark listens to a network connection in real-time, grabs entire streams of traffic; tens of thousands at a time. 
2. Filtering: Able to filter data to obtain information you need to see. 
3. Visualization: Allows to visualize entire conversations and network streams. 
