Welcome to the DHCP_Protocol_Assignment!

## Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.

### a) Are DHCP messages sent over UDP or TCP?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/8fd82525-2ed5-4ea8-8c26-ecbfb73f21ad)

From the Above Screenshot, While Analyzing DHCP it is sent over UDP.

### b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/59c67f38-756e-4cf8-bc71-61518bba4310)

From the Above Screenshot, We can Analyze the timing datagram in the time column, Analyzing the graph can be seen in Statistics > flow graph.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/43bb1928-74d4-4400-b8c6-bf8f63cc755e)

From the above Screenshot, for each packet initiated from client to server, the source and destination port numbers are:
> Source Port: 68 

> Destination Port: 67

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/983d0128-adca-4723-903e-4070b664ea22)

From the above Screenshot, for each packet initiated from server to client, the source and destination port numbers are:
> Source Port: 67

> Destination Port: 68

### c) What is the link-layer (e.g., Ethernet) address of your host?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/e4b5b380-6102-4bcf-a716-ec6ee716f85b)

From the Above Screenshot, While Analyzing the Packet sent form server to client, The link-layer address of the host is **00:06:25:da:af:73**                               

### d) What values in the DHCP discover message differentiate this message from the DHCP request message?

DHCP Discover Packet
![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/1566a8e3-7464-4220-aa54-cd52813260ec)

DHCP Request Packet
![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/e9e025e5-6f51-4d99-80a1-82983b651542)


### e) What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the 
Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/8f313d60-a0f1-471a-87ac-5b37e1be7487)

From the Above Screenshot, The Transaction-ID of First DHCP messages are **0x3e5e0ce3** and the values of the Transaction-ID in the second set of DHCP messages are **0x3a5df7d9**. The Purpose of the Transaction-ID field DHCP Protocol is to uniquely identify messages sent from the client to server and vice versa. for example, if DHCP request has been made concurrently we need to identify correctly the flow of DHCP (Discover/Offer/Request/ACK).

### f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/8efb6bd5-f70c-4087-a838-f8aebb34b3cf)

From the Above Screenshot, DHCP Discover, DHCP Request Which is sent from the client to server, the client IP address in the IP datagram is **0.0.0.0**.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/617b8c53-6322-4109-87af-17be3b17c69d)

From the Above Screenshot, DHCP Offer, DHCP ACK Which is sent from the server to client, the client IP address in the IP datagram is **255.255.255.255** Which is Broadcast Address.

### g) What is the IP address of your DHCP server?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/cada19ad-6deb-490e-af67-8db6df9407ee)

From the Above Screenshot, while analyzing the DHCP OFFER packet which is sent from server to client, The IP Address of the DHCP Server is **192.168.1.1**.

### h) What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/3eb8b96d-13f6-449c-912e-62cc3d045a6f)

From the Above Screenshot, While Analyzing the DHCP Offer sent from server to client, DHCP Offering IP Address to the host is **192.168.1.101**.

### i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so, what is the IP address of the agent?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/897cbb69-6b98-4194-9fb9-97805e7ac1c0)

From the Above Screenshot, there is no relay agent between the host and the DHCP Server, we can confirm it by inspecting any packet in the DHCP (Discover/Offer/Request/ACK) the Relay Agent Address is **0.0.0.0**.

### j) Explain the purpose of the router and subnet mask lines in the DHCP offer message.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/f0d8efa3-dcfb-42ca-a73e-3c3a20b99552)

The subnet mask line in the DHCP offer message denotes in which sub network our client system should be, and the router address is the gateway address for our client system which is used sent and receive packets from other networks.

### k) In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/36e096bf-653a-4081-a612-50ad246d9925)

The Client does not accept the IP address to the first server OFFER message, and the requested IP address in the DHCP Request message is in the **Option: (50) Requested IP Address (192.168.1.101)**.

### l) Explain the purpose of the lease time. How long is the lease time in your experiment?

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/73657eb2-ace2-403d-8fd4-9ba896d220c0)

In DHCP Protocol the lease time is used to manage the IP address of the Client, It will give the duration of the IP address of the Client System which is assigned by DHCP. After the lease time the IP address can be assigned to the other system.

### m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?

The purpose of DHCP release message is to inform the DHCP Server that the client system does not require IP Address and other network Configuration. The DHCP server does not issue an acknowledgment of receipt of the client's DHCP request. If the Client's DHCP release message is lost it won't be a serious concern as the System will release its IP configuration after the expiration of the lease time. 

### n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.

![image](https://github.com/giridharan-6701/DHCP_Protocol_Assignment/assets/94190302/ade42958-c1d6-46fc-8621-379b1875bbac)

From the Above Screenshot, The ARP packets are sent After Client initiated the DHCP Configuration, ARP packets are sent from Server as a Broadcast Message to all the devices connected to the server, The reason is to check that the Server Offered IP Address to the DHCP initiated Client System already in use or not, if any system already has Server Offered IP Address the Server will assign another IP Address to the DHCP initiated Client System. In ARP Cache of the Server it will contain the list of Devices IP Address associated with their MAC address, in this way server can offer different IP address to the Different Client systems without having conflicts.