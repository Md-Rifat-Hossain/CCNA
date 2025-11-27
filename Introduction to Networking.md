### What is Network?

A computer network can be described as a system of interconnected devices that can communicate using some common standards called the Internet protocol suite or TCP/IP.

Types of Computer Networks

Listed below are the most common types of computer networks:

Local Area Network (LAN) – LANs are commonly used in small to medium size companies, households, buildings, etc., with limited space.
Personal Area Network (PAN) – PAN covers a short distance of 10 meters. Bluetooth is an example of PAN.
Metropolitan Area Network (MAN) – MANs are used in a single geographic region, such as a city or town.
Wide Area Network (WAN) – WANs cover larger areas like different states and countries.
Wireless Local Area Network (WLAN) – Wireless LAN is used for wireless networks, connecting wired and wireless devices.


### Local area network (LAN)

This type of network is usually capable of achieving high data transfer rate (up to 10 Gbps!) at low cost.
Some of the most popular LAN technologies are Ethernet, Token Ring and FDDI. Most LAN networks use TCP/IP to communicate. Twisted-pair cabling is usually used in a LAN.
Ethernet is by far the most popular wired LAN technology. It defines wiring, signaling, connectors, frame formats, protocol rules, etc. Most modern LANs also support the wireless LAN (WLAN) technology, 
defined by the IEEE 802.11 standards. WLANs use radio waves instead of wires or cables for links between devices.

NOTE
The term metropolitan area network is used to describe a network in a single metropolitan area, hence the name. This type of network is usually bigger than a LAN and smaller than a WAN. An example of this type of network would be a network that connects two company offices inside the same city.


### OSI Model

Here is a brief description of each of the layers of the OSI model.

Physical Layer – defines how to move bits from one device to another. It details how cables, connectors, and network interface cards are supposed to work and how to send and receive bits.

Data Link Layer – encapsulates a packet in a frame. A frame contains a header and a trailer that enable devices to communicate. A header (most commonly) contains a source and destination MAC address. A trailer contains the Frame Check Sequence field, which detects transmission errors. The data link layer has two sublayers:

Logical Link Control – used for flow control and error detection.

Media Access Control – used for hardware addressing and controlling the access method.

Network Layer – defines device addressing, routing, and path determination. Device (logical) addressing is used to identify a host on a network (e.g. by its IP address).

Transport Layer – segments big chunks of data received from the upper layer protocols. Establishes and terminates connections between two computers. Used for flow control and data recovery.

Session Layer – defines establishing and terminating a session between the two systems.

Presentation Layer – defines data formats. Compression and encryption are defined at this layer.

Application Layer – this layer is the closest to the user. It enables network applications to communicate with other network applications.

The following table shows which protocols reside on which layer of the OSI model:

- Application --> HTTPS
- Presentation --> MIME
- Session -->SSL, NetBIOS
- Transport --> TCP,UDP
- Netwrok --> IP, ICMP
- Data Link --> PPP,HDLC
- Physical -->Ethernet

### TCP/IP Model 
Layers

Network Access Layer – defines the protocols and hardware required to deliver data across a physical network.
Internet Layer – defines the protocols for logically transmitting packets over the network.
Transport Layer – defines protocols for setting up the level of transmission service for applications. This layer is responsible for the reliable transmission of data and the error-free delivery of packets.
Application Layer – defines protocols for node-to-node application communication and provides services to the application software running on a computer.

### TCP/IP suite of protocols

The TCP/IP suite is a set of protocols used on computer networks today (most notably on the Internet). It provides an end-to-end connectivity by specifying how data should be packetized, addressed, transmitted, routed and received on a TCP/IP network.
Some of the protocols included in the TCP/IP suite are:
ARP (Address Resolution Protocol) – used to associate an IP address with a MAC address.
IP (Internet Protocol) – used to deliver packets from the source host to the destination host based on the IP addresses.
ICMP (Internet Control Message Protocol) – used to detects and reports network error conditions. Used in ping.
TCP (Transmission Control Protocol) – a connection-oriented protocol that enables reliable data transfer between two computers.
UDP (User Datagram Protocol) – a connectionless protocol for data transfer. Since a session is not created before the data transfer, there is no guarantee of data delivery.
FTP (File Transfer Protocol) – used for file transfers from one host to another.
Telnet (Telecommunications Network) – used to connect and issue commands on a remote computer.
DNS (Domain Name System) – used for host names to the IP address resolution.
HTTP (Hypertext Transfer Protocol) – used to transfer files (text, graphic images, sound, video, and other multimedia files) on the World Wide Web.

* ARP (Address Resolution Protocol) – used to associate an IP address with a MAC address.
* IP (Internet Protocol) – used to deliver packets from the source host to the destination host based on the IP addresses.
* ICMP (Internet Control Message Protocol) – used to detects and reports network error conditions. Used in ping.
* TCP (Transmission Control Protocol) – a connection-oriented protocol that enables reliable data transfer between two computers.
* UDP (User Datagram Protocol) – a connectionless protocol for data transfer. Since a session is not created before the data transfer, there is no guarantee of data delivery.
* FTP (File Transfer Protocol) – used for file transfers from one host to another.
* Telnet (Telecommunications Network) – used to connect and issue commands on a remote computer.
* DNS (Domain Name System) – used for host names to the IP address resolution.
* HTTP (Hypertext Transfer Protocol) – used to transfer files (text, graphic images, sound, video, and other multimedia files) on the World Wide Web.

The following table shows which protocols reside on which layer of the TCP/IP model:

| Layer        | Protocols                                     |
|--------------|------------------------------------------------|
| Application  | HTTP, DNS, FTP, SNMP, Telnet, NFS             |
| Transport    | TCP, UDP                                      |
| Internet     | IPv4, IPv6, ICMP                              |
| Link         | Ethernet (IEEE 802.3), Token Ring, FDDI, ARP  |

## Encapsulation in OSI and TCP/IP Models
The term encapsulation is used to describe a process of adding headers and trailers around some data. 
For example, here is what happens when you send an email using your favourite email program (such as Outlook or Thunderbird):

* the email is sent from the Application layer to the Transport layer.
* the Transport layer encapsulates the data and adds its own header with its own information, such as which port will be used and passes the data to the Internet layer
* the Internet layer encapsulates the received data and adds its own header, usually with information about the source and destination IP addresses. The Internet layer than passes the data to the Network Access layer
* the Network Access layer is the only layer that adds both a header and a trailer. The data is then sent through a physical network link.

 ###  Each packet (header + encapsulated data) defined by a particular layer has a specific name:

* Frame – encapsulated data defined by the Network Access layer. A frame can have both a header and a trailer.
* Packet – encapsulated data defined by the Network layer. A header contains the source and destination IP addresses.
* Segment – encapsulated data as defined by the Transport layer. Information such as the source and destination ports or sequence and acknowledgment numbers are included in the header.
