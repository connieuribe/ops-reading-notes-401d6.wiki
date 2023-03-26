<!---
Begin with a statement addressing why this topic matters as it relates to what you are studying in this module.
--->
# VPC
[What is a Virtual Private Cloud(VPC)](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)
![VPC](https://cf-assets.www.cloudflare.com/slt3lc6tev37/4Tn2beFlmE1Xa8nt6ddphE/c6e9e80aaa3e975dcc798b8e0329949a/virtual-private-cloud.svg)
1. How can one host within a VPC any services that need to be public?
    - A private cloud, however, is single-tenant. A private cloud is a cloud service that is exclusively offered to one organization. A virtual private cloud (VPC) is a private cloud within a public cloud; no one else shares the VPC with the VPC customer.
2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
    - Subnets: private addresses that are not accessible via the public internet.
    - VLAN: a way to partition a network, but the partitioning takes place at a different layer within the OSI model. 
    - VPN: A VPC will have a dedicated subnet and VLAN that are only accessible by the VPC customer. This prevents anyone else within the public cloud from accessing computing resources within the VPC.
3. What are the trade-offs of using a VPC vs traditional infrastructure?
    - VPC offers scalability, easy hybrid cloud deployment, better performance, and better security. 