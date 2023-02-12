# Windows Command Line Tools
[UpGuard: What is an SMB Port + Ports 445 and 139 Explained](https://www.upguard.com/blog/smb-port)

[A+ Certification Cheat Sheet](https://gcit.enschool.org/ourpages/auto/2017/8/2/56105037/220%20901%20Cheat%20Sheet%202017.pdf)

[Professor Messer: Microsoft Command Line Tools – CompTIA A+ 220-1002 – 1.4](https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/)


SMB protocol was create in 1980s by IBM. It works through client-server approach. This protocol facilitates file sharing between computers. Once connected, it allows users to make request to a file server and access resources like printer sharing. SMB enables file sharing through port 445 or 139. Port 445 is used by a newer version of SMB, so it allows SMB to communicate over the internet. 

SMB implementations include: SMB 1.0 (1984), Samba (1992), CIFS (1996), NQ (1998), Netsmb (2004), SMB 2.0 (2006), Tuxera SMB (2009), Likewise (2009), SMB 2.1 (2010), SMB 3.0 (2012), MoSMB (2012), SMB 3.02 (2014), SMB 3.1.1 (2015).

Open ports can be a potential security risk "when the service listening to the port is misconfigured, unpatched, vulnerable to exploits, or has poor network security rules." Here is a list to reduce and potentially eliminate any security risk: 
- patch everything and keep everything up-to-date 
- back-up your data to at least one other secure location 
- use a firewall or endpoint protection 
- use a virtual private network (VPN) 
- implement virtual local area networks (VLANs)
- use MAC Address Filtering

