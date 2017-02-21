### What is internet?
The Internet is a computer network that interconnects hundreds of millions of computing devices throughout the world. Increasingly, however, nontraditional Internet end systems such as laptops, smartphones, tablets, TVs, gaming consoles, Web-cams, automobiles, environmental sensing devices, picture frames, and home electrical and security systems are being connected to the Internet. 
				
### What is a packet switch?
A packet switch takes a packet arriving on one of its incoming communication links and forwards that packet on one of its outgoing communication links. Packet switches come in many shapes and flavors, but the two most prominent types in today’s Internet are **routers and link-layer switches**. Both types of switches forward packets toward their ultimate destinations. **Link-layer switches are typically used in access networks, while routers are typically used in the network core**. The sequence of communication links and packet switches traversed by a packet from the sending end system to the receiving end system is known as a route or path through the network. 

### What are ISPs?
**End systems access the Internet through Internet Service Providers (ISPs), including residential ISPs such as local cable or telephone companies; corporate ISPs;** university ISPs; and ISPs that provide WiFi access in airports, hotels, coffee shops, and other public places. Each ISP is in itself a network of packet switches and communication links. ISPs provide a variety of types of network access to the end systems, including residential broadband access such as cable modem or DSL, high-speed local area network access, wireless access, and 56 kbps dial-up modem access. **ISPs also provide Internet access to content providers, connecting Web sites directly to the Internet.** The Internet is all about connecting end systems to each other, so the ISPs that provide access to end systems must also be interconnected. These lower-tier ISPs are interconnected through national and interna- tional upper-tier ISPs such as Level 3 Communications, AT&T, Sprint, and NTT.

### What is an RFC?
This is where standards come into play. Internet standards are developed by the Internet Engineering Task Force (IETF)[IETF 2012]. **The IETF standards documents are called requests for comments (RFCs). **RFCs started out as general requests for comments (hence the name) to resolve network and protocol design problems that faced the precursor to the Internet. **They define protocols such as TCP, IP, HTTP (for the Web), and SMTP (for email). **
					
### How is Internet an API (Application Programming Interface)?
End systems attached to the Internet provide an Application Programming Interface (API) that specifies how a program running on one end system asks the Internet infrastructure to deliver data to a specific destination program running on another end system. This Internet API is a set of rules that the sending program must follow so that the Internet can deliver the data to the destination program. 

### What is a protocol?
_A protocol defines the format and the order of messages exchanged between two or more communicating entities, as well as the actions taken on the transmission and/or receipt of a message or other event. _ As an example of a computer network protocol with which you are probably familiar, consider what happens when you make a request to a Web server, that is, when you type the URL of a Web page into your Web browser. First, your computer will send a connection request message to the Web server and wait for a reply. The Web server will eventually receive your connection request message and return a connection reply message. Knowing that it is now OK to request the Web document, your computer then sends the name of the Web page it wants to fetch from that Web server in a GET message. Finally, the Web server returns the Web page (file) to your computer. 

### What are different parts of a computer network?
* #### **Network Edge/End Systems**
* End systems are also referred to as hosts because they host (that is, run) application programs such as a Web browser program, a Web server program, an e-mail client program, or an e-mail server program. Hosts are sometimes further divided into two categories: clients and servers.
* #### **Access Networks**
* Access Network is the network that physically connects an end system to the first router (also known as the “edge router”) on a path from the end system to any other distant end system.  
