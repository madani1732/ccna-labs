# Day 06 - Commands

No lab in this lesson. These are the commands shown in the video.

## Command Reference

### 1. View the ARP table
```
arp -a
```
Windows / macOS / Linux.

```
show arp
```
Cisco IOS, from privileged exec mode.

### 2. Ping
```
ping 192.168.1.3
ping 192.168.1.3 size 36
```
- `ping <ip>` tests reachability. Cisco IOS sends 5 pings of 100 bytes by default.
- `size 36` sends a 36-byte ping. The frame gets 10 bytes of padding to reach the 46-byte minimum payload.

### 3. View the MAC address table
```
show mac address-table
```
Columns: VLAN, MAC Address, Type, Ports.

### 4. Clear the MAC address table

**Option 1: clear ALL dynamic MAC addresses**

Use it when I want to empty the whole table.
```
clear mac address-table dynamic
```

**Option 2: clear ONE specific MAC address**

Use it when I want to remove only one device from the table.
```
clear mac address-table dynamic address <mac-address>
```

**Option 3: clear all MAC addresses learned on ONE interface**

Use it when I want to remove everything learned on one port.
```
clear mac address-table dynamic interface <interface-id>
```

> Note: all 3 commands clear only **dynamic** entries.