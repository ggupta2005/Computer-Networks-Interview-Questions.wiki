### What is internet?
The Internet is a computer network that interconnects hundreds of millions of computing devices throughout the world. Increasingly, however, nontraditional Internet end systems such as laptops, smartphones, tablets, TVs, gaming consoles, Web-cams, automobiles, environmental sensing devices, picture frames, and home electrical and security systems are being connected to the Internet. 
				
### What is a packet switch?
A packet switch takes a packet arriving on one of its incoming communication links and forwards that packet on one of its outgoing communication links. Packet switches come in many shapes and flavors, but the two most prominent types in today’s Internet are **routers and link-layer switches**. Both types of switches forward packets toward their ultimate destinations. **Link-layer switches are typically used in access networks, while routers are typically used in the network core**. The sequence of communication links and packet switches traversed by a packet from the sending end system to the receiving end system is known as a route or path through the network. 

### What are ISPs?
**End systems access the Internet through Internet Service Providers (ISPs), including residential ISPs such as local cable or telephone companies; corporate ISPs;** university ISPs; and ISPs that provide WiFi access in airports, hotels, coffee shops, and other public places. Each ISP is in itself a network of packet switches and communication links. ISPs provide a variety of types of network access to the end systems, including residential broadband access such as cable modem or DSL, high-speed local area network access, wireless access, and 56 kbps dial-up modem access. **ISPs also provide Internet access to content providers, connecting Web sites directly to the Internet.** The Internet is all about connecting end systems to each other, so the ISPs that provide access to end systems must also be interconnected. These lower-tier ISPs are interconnected through national and interna- tional upper-tier ISPs such as Level 3 Communications, AT&T, Sprint, and NTT.

### What is an RFC?
This is where standards come into play. Internet standards are developed by the Internet Engineering Task Force (IETF)[IETF 2012]. **The IETF standards documents are called requests for comments (RFCs)**. RFCs started out as general requests for comments (hence the name) to resolve network and protocol design problems that faced the precursor to the Internet. **They define protocols such as TCP, IP, HTTP (for the Web), and SMTP (for email)**.
					
### How is Internet an API (Application Programming Interface)?
End systems attached to the Internet provide an Application Programming Interface (API) that specifies how a program running on one end system asks the Internet infrastructure to deliver data to a specific destination program running on another end system. This Internet API is a set of rules that the sending program must follow so that the Internet can deliver the data to the destination program. 

### What is a protocol?
**A protocol defines the format and the order of messages exchanged between two or more communicating entities, as well as the actions taken on the transmission and/or receipt of a message or other event**. As an example of a computer network protocol with which you are probably familiar, consider what happens when you make a request to a Web server, that is, when you type the URL of a Web page into your Web browser. First, your computer will send a connection request message to the Web server and wait for a reply. The Web server will eventually receive your connection request message and return a connection reply message. Knowing that it is now OK to request the Web document, your computer then sends the name of the Web page it wants to fetch from that Web server in a GET message. Finally, the Web server returns the Web page (file) to your computer. 

### What are different parts of a computer network?
* **Network Edge/End Systems**
End systems are also referred to as hosts because they host (that is, run) application programs such as a Web browser program, a Web server program, an e-mail client program, or an e-mail server program. Hosts are sometimes further divided into two categories: clients and servers.
* **Access Networks**
Access Network is the network that physically connects an end system to the first router (also known as the “edge router”) on a path from the end system to any other distant end system.  

### What are the different types of delays suffered by the packets in a network? Explain each of network delay.
The most important of the network delays seen by the packets are the nodal **processing delay, queuing delay, transmission delay, and propagation delay**.
* Processing Delay. The time required to examine the packet’s header and determine where to direct the packet is part of the processing delay. The processing delay can also include other factors, such as the time needed to check for bit-level errors in the packet that occurred in transmitting the packet’s bits from the upstream node to router.
* Queueing Delay. At the queue, the packet experiences a queuing delay as it waits to be transmitted onto the link. The length of the queuing delay of a specific packet will depend on the number of earlier-arriving packets that are queued and waiting for transmission onto the link. If the queue is empty and no other packet is currently being transmitted, then our packet’s queuing delay will be zero. On the other hand, if the traffic is heavy and many other packets are also waiting to be transmitted, the queuing delay will be long.  
* Transmission Delay. This is the amount of time required to push (that is, transmit) all of the packet’s bits into the link. Assuming that packets are transmitted in a first-come-first-served manner, as is common in packet-switched networks, our packet can be transmitted only after all the packets that have arrived before it have been transmitted. If the length of the packet is L-bits and R is the transmission “rate is bit per second”, then the transmission delay is “L/R seconds”.
* Propagation Delay. Once a bit is pushed into the link, it needs to propagate to router B. The time required to propagate from the beginning of the link to router B is the propagation delay. The bit propagates at the propagation speed of the link. That is, the propagation delay is d/s, where d is the physical distance between router A and router B and s is the propagation speed of the link. 

### What is the total delay suffered by node in a router?
If we let **dproc, dqueue, dtrans, and dprop** denote the processing, queuing, transmission, and propagation delays respectively, then the total nodal delay is given by
					
**dnodal = dproc + dqueue + dtrans + dprop **

### Describe the difference between the transmission delay and propagation delay.
The transmission delay is the amount of time required for the router to push out the packet; it is a function of the packet’s length and the transmission rate of the link, but has nothing to do with the distance between the two routers. The propagation delay, on the other hand, is the time it takes a bit to propagate from one router to the next; it is a function of the distance between the two routers, but has nothing to do with the packet’s length or the transmission rate of the link. 

### How do we compute the queuing delay at a particular node?
The queuing delay can vary from packet to packet. For example, if 10 packets arrive at an empty queue at the same time, the first packet transmitted will suffer no queuing delay, while the last packet transmitted will suffer a relatively large queuing delay (while it waits for the other nine packets to be transmitted). Therefore, when characterizing queuing delay, one typically uses statistical measures, such as average queuing delay, variance of queuing delay, and the probability that the queuing delay exceeds some specified value. 

