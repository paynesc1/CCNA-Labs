Lab Objective:

The objective of this lab exercise is for you to learn and understand how to configure IPv6 addresses on Cisco routers using address autoconfiguration and eui-64 addressing.

Lab Purpose:

Configuring IPv6 addressing is one of your most fundamental tasks as a Cisco engineer. In the exam, you may also be asked to configure an IPv6 address using Stateless Address Autoconfiguration (SLACC) as well as eui-64 addressing.


My Words:
I accidentally added a loopback address to R1 that was meant for R3
I had to research how to remove
It was easier than I thought using the "no ipv6 add [address]"
We verified our interfaces with "show ipv6 int brief"

Otherwise we manually set up the R1 ipv6 address
On R3, we used Stateless Address Auto-Configuration and EUI-64 to configure our host portion
We confirmed our address with "show ipv6 int FastEthernet0/0"

We also confirmed our EUI-64 loopback address, the F:FEE in the address is one indicator


Commands used:
ipv6 add autoconfig,
show ipv6 int [interface]
