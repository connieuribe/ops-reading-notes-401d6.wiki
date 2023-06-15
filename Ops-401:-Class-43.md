# Sniffing and Evasion
[What is a sniffing attack and how can you defend it?](https://web.archive.org/web/20221003010559/https://www.greycampus.com/blog/information-security/what-is-a-sniffing-attack-and-how-can-you-defend-it)

1. Explain a Sniffing attack using non-technical terms.
-  Sniffing is usually performed to analyze the network usage, troubleshooting network issues, monitoring the session for development and testing purpose. Any network packet having information in plain text can be intercepted and read by the attackers. This information can be usernames, passwords, secret codes, banking details or any information which is of value to the attacker.
2. What are the two types of sniffing attacks and what are some pros and cons of each approach?
- Passive Sniffing: It does not take into account that the traffic is not meant for other destinations. The sniffer can sit there undetected for a long time and spy on the network
- Active Sniffing: the sniffer will flood the switch with bogus requests so that the CAM table gets full. Once the CAM is full the switch will act as a switch and send the network traffic to all ports. Now, this is legitimate traffic that gets distributed to all the ports. 
3. How does encryption protect traffic against sniffing attacks?
- Ensures that even if the traffic is being sniffed, the attacker will not be able to make sense of it. 