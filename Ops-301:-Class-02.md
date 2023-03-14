# Network scanning with NMAP
<!---
Begin with a statement addressing why this topic matters as it relates to what you are studying in this module.
--->
[What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)
1. What is a port?
    - A port is a virtual location where networking communication starts and ends. There are two kinds of network ports (TCP and UDP). 
2. What does a port scanner send to a port to check the current status?
    - A port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response
3. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
    1. Open, Accepted - The computer responds and asks if there is anything it can do for you. 
    2. Closed, Not Listening - The computer responds that "This port is currently in use and unavailable at this time"
    3. Filtered, Dropped, Blocked - Thie computer doesn't even bother to respond
4. What is the difference between TCP and UDP?
    - **TCP** is connection-oriented. The connection is established via a three-way handshake [Source](https://www.spiceworks.com/tech/networking/articles/tcp-vs-udp/#:~:text=TCP%20is%20connection%2Doriented%20while%20UDP%20is%20connectionless&text=The%20connection%20is%20established%20via,UDP%20is%20a%20connectionless%20protocol.)
    - **UDP** is connectionless

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
1. List and describe the ports used for the following:

|List   | Port  | Description                  |
|-------|-------|-------------                 |
|Telnet |tcp/23 |Telecommunication Network. |
|SSH    |tcp/22 |Encrypted communication.   |
|DNS    |udp/53 or tcp/53|Converts names to IP addresses|
|SMTP   |tcp/25 or *tcp/587(TLS encryption)*|Simple Mail Transfer Protocol   |
|HTTP   |tcp/80 |Hypertext Transfer Protocol|
|HTTPS  |tcp/443|Encrypted Hypertext Transfer Protocol|
|RDP    |tcp/3389   |Remote Desktop Protocol   |

Ping: port numbers belong to transport layer protocols, such as TCP and UDP. Port numbers help identify where an Internet or other network message is forwarded when it arrives [source](https://phoenixnap.com/kb/ping-specific-port) |