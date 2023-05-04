# Intrusion Detection and Prevention Systems (IDS/IPS)
[The Pros and Cons of Network Intrusion Detection Systems](https://blog.rapid7.com/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)
1. List 2 differences between firewalls and an IDS?
- A firewall is configured to block any malicious attacks, an IDS is there to detect whether someone or something is trying up to suspicious or nefarious activity. When it detects something, it notifies the system administrator. If the system administrator does not stop the attack, it will procceed until something or someone stops it. The firewall is set so that it will stop attacks from happening. An IDS can notify security personnel of infections, spyware or key loggers, as well as accidental information leakage, security policy violations, unauthorized clients and servers, and even configuration errors.
2. Under what circumstances would you choose a network-based IDS over a host-based IDS?
- Network-based sensors have a quicker response than host-based sensors and they are also easier to implement. An NIDS can detect attacks that an HIDS will miss because it looks at packet headers in real-time. an HIDS will also be able to pick up some things that an NIDS will miss, such as unauthorized users making changes to the system files. NIDS is that they detect incidents in real-time, allow for quicker responses. 
3. Name 3 major drawbacks of a NIDS?
- They Will Not Prevent Incidents By Themselves
- An Experienced Engineer Is Needed to Administer Them
- They Do Not Process Encrypted Packets
- IP Packets Can Still Be Faked
- False Positives Are Frequent
- They Are Susceptible to Protocol Based Attacks