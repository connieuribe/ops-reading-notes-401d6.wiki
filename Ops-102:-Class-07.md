# Network Connectivity
Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Reading
## [SSH Protocol](https://www.ssh.com/ssh/protocol/)

#### 1. What is the Secure Shell (SSH) Protocol?
> SSH protocol also called Secure Shell uses the Linux SSH command for a SSH client and server connection. It is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication and it protects communications security and integrity with strong encryption. -from article 

#### 2. What are the typical uses of the SSH protocol?
> The protocol is used in corporate networks for
 > - providing secure access for users and automated processes
 > - interactive and automated file transfers
 > - issuing remote commands
 > - managing network infrastructure and other mission-critical system components.
-from article 

#### 3. How does the SSH protocol work?
> The connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server. Basically, it uses encryption to to set up the connection and it also uses encryption to exchange data.
![SSH client and server communication](https://www.ssh.com/hs-fs/hubfs/SSH_Client_Server.png?width=556&name=SSH_Client_Server.png)
#### 4. How is the data kept safe when transmitted between the SSH client and server?
> There are several options such as passwords and public key authentication. The SSH keys are cryptographic key pair (public and private key). The public key is configure on the server to grant access to anyone with the private key. Once access has been granted, the data transmitted is encrypted. The traffic between the communicating parties is protected with industry standard strong encryption algorithms (such as AES (Advanced Encryption Standard)), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 (Standard Hashing Algorithm)).
-from article 

#### 5. What is SFTP?
> SSH File Transfer Methods

## [What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

#### 1. What is Windows Remote Desktop Connection?
> According to the article: The Windows Remote Desktop Connection tool gives users the ability to connect to a remote Windows PC or server over the internet or on a local network, giving them full access to the tools and software installed on it.

#### 2. What is RDP?
> The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location. Key peripherals like your keyboard and mouse are shared with the remote machine, allowing you to use and control it as if you were sat right in front of it. -from article 

#### 3. What is the RDP port number?
> 3389
