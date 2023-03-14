# Network Traffic Analysis with Wireshark
<!---
Begin with a statement addressing why this topic matters as it relates to what you are studying in this module.
--->
[Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)
![ISO Image](https://media.geeksforgeeks.org/wp-content/uploads/computer-network-osi-model-layers.png)
1. What does “OSI” stand for?
    - OSI stands for Open Systems Interconnection.
    - All 7 layers work collaboratively to transmit the data from one person to another across the globe. 
2. List the 7 layers of the OSI model and what each one is responsible for.
    1. **Physical Layer:** The lowest layer of the OSI. It responsable for the actual physical connection between the devices. Any information in the layer is in the form of bits. Any data in this layer is in bits and any data received is converted into 0s and 1s. 
    - **Functions:** 
        - Bit Syncchronization
        - Bit rate control
        - Physical topologies
        - Transmission mode
    - *Examples: Hub, repeater, modem, cables*
    2. **Data Link Layer (DLL):** The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. When a pacet arrives in a network, it is the responsability of DLL to transmit it to the Host using its MAC address. Two Sublayers:
        1.  Logical Link Control (LLC)
        2.  Media Access Control (MAC)
    - **Functions:** 
        - Framing
        - Physical addressing
        - Error control
        - Flow control
        - Access control
    - *Examples: Switch and bridge*
    3. **Network Layer:** The purpose of this layer is for the transmission of data from one host to the other located in different networks. It also handles packet routing.  
    - **Functions:** 
        - Rounting
        - Logical addressing
    4. **Transport Layer:** Provides services to the aplicaiton layer and takes services from the network layer. It can also be refered as SEgments. It is responsible for the End to End Delivery of the complete message. *Sender's Side-* receives data fromthe uper layers and performs segmentation. *Receiver's Side-* reads the port number from its header and forwards the Data to the specific application. 
        a. Connection-Oriented Service
        b.Connectionless Service
    - **Functions:** 
        - Segmentation and reassembly
        - Service point addressing
    
    5. **Session Layer:** This layer is responsible for establishiment of connection, maintenance of sessions, authentication, and also ensures security. 
    - **Functions:** 
        - Session establishment, maintenance, and termination
        - Synchronization
        - Dialog control
    - *Examples: *
    6. **Presentation Layer:** Also called the translation layer. The data from the applicaiton layer is extracted and manipulated as per the required format to transmit over the network. 
    - **Functions:** 
        - Translation
        - Encryption/Decryption
        - Compression
    7. **Application Layer:** This layer produces the data, which has to be transferred over the network. This layer also serves to receive the data from the network and displaying the information. 
    - **Functions:** 
        - Network Virtual Terminal
        - FTAM-File transfer access and management
        - Mail services
        - Directory services
    - *Examples: Browsers, Skype Messenger, etc.*
![ISO in a nutshell](https://media.geeksforgeeks.org/wp-content/uploads/20220511230638/OSImodelakhilabhilash01.png)
3. Which layers are the “hardware layers”? What does that mean?
    - The Network Layer, Data Link Layer, and Physical Layer are known as the Lower Layers or Hardware Layers. 
4. Which layers are the “software layers”? What does that mean?
    - The Application Layer, the Presentation Layer, and the Session Layer are know as the Software Layers or the Upper Layers.

[What Is Wireshark and How Is It Used](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
* Feel free to stop at “How to Use Wireshark”
1. What is Wireshark?
    - It is a network protocol analyzer, It captures packets from a network connection. It is a packet sniffer that does three things: packet capture, filtering, and visualization. 
2. What is a packet?
    - Packet is the name given to a discrete unit of data in a typical Ethernet network.
3. What 3 high-level things does Wireshark accomplish?
    - It is a packet sniffer that does three things: packet capture, filtering, and visualization.

#
- [Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)
- [Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)
- [Packet, routers, and reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)