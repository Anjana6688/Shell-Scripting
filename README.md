07/12/2026
20th session:
PublicIP vs PrivateIp:
=====================
175.1.2.3 -->It contains 4 digits so IPV4
every server has two ips public and private ip,in that private ip is mandatry.
PublicIp allocation is managed by AWS.
PrivateIP is managed by CIDR(Classless Inter-Domain Routing).
In AWS while creating your own VPC,you can observe CIDR range this will decide the private IP range.
Public Ip unique golbally,privateIP has unique inside/internally VPC,same ip can use in different ips.

