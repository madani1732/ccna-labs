# Day 06 - Ethernet LAN Switching (Part 2)

## Goal

Understand how ARP, ping, and the MAC address table work inside a LAN.

## Note

This lesson is theory only. There is no lab today. The lab is in Day 07.

## What I learned

* ARP finds the MAC address when I know the IP address.
* ARP request is a broadcast (FFFF.FFFF.FFFF). ARP reply is a unicast.
* Ping uses ICMP echo request and ICMP echo reply. It needs ARP first.
* The first ping can fail because the PC is busy doing ARP.
* A switch floods broadcast and unknown unicast frames, but not known unicast frames.
* Dynamic MAC addresses are removed after 5 minutes (aging).
* Minimum Ethernet payload is 46 bytes. Padding is added if the payload is smaller.
* Ethernet Type: IPv4 = 0x0800, IPv6 = 0x86DD, ARP = 0x0806.

## Files

\- commands.md: the commands from the lesson

