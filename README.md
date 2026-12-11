# Cisco Packet Tracer DHCP Lab

This lab demonstrates router-based IPv4 DHCP across four room LANs. Four Cisco 1841 routers each serve a local LAN through a Cisco 2950-24 switch. The topology includes 13 PCs with DHCP enabled.

| Pool | Router | Network | Default gateway |
| --- | --- | --- | --- |
| ROOM1 | R1 | 198.168.1.0/24 | 198.168.1.254 |
| ROOM2 | R2 | 10.0.0.0/8 | 10.255.255.254 |
| ROOM3 | R3 | 120.20.1.0/24 | 120.20.1.254 |
| ROOM4 | R4 | 120.2.0.0/24 | 120.2.0.254 |

## Project files

- [Packet Tracer project](Dhcp.pkt), saved in Packet Tracer 6.2.0.0052
- [DHCP lab report (PDF)](DHCP%20Lab%20Documentation.pdf)
- [Editable lab report (Word)](DHCP%20Lab%20Documentation.docx)
- `cisco-packet-tracer-dhcp.zip`, a portable copy of the project, reports, and README

## Run the lab

1. Open `Dhcp.pkt` in Cisco Packet Tracer.
2. On a PC in each room, open **Desktop > IP Configuration** and select **DHCP**.
3. Run `ipconfig` in the PC's Command Prompt and compare the address, mask, and gateway with the report.
4. Ping the room gateway, then use `show ip dhcp binding` on its router to check the lease.
5. To observe the DHCP exchange, filter for DHCP in Simulation mode and trigger a fresh request.

The saved project confirms the router settings and client DHCP configuration. Lease assignment and ping results require a live simulation. Communication between room LANs requires routes to the remote subnets.
