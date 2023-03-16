# Routing
<!---
Begin with a statement addressing why this topic matters as it relates to what you are studying in this module.
--->
[VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)
1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
    - Not attached mode can be useful for testing 
2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
    - When using bridge adapter, you can access a host machine, hosts of the physical network and external networks, including internet from a VM.
    ![Bridge adapter](https://www.nakivo.com/blog/wp-content/uploads/2019/07/VirtualBox-network-settings-%E2%80%93-bridged-networking.webp)
3. What are the three options of promiscuous mode and what does each do?
    - *Deny*: Any traffic that is not intened to the virtual network adapter of the VM is hidden from the VM. This option is set by default. 
    - *Allow VMs*: All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs. 
    - *Allow All*: There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic. 
4. What is Port Forwarding?
    - It is the process of intercepting traffic addressed to the appropriate IP address and prot in addition to redirecting that traffic to a different IP address and/or port. 


#
- [Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)
- [Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)
- [Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)
- [Network Switching Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)
