# DHCP on a wireless router | Cisco Packet Tracer

I connected three PCs to the Ethernet ports of a WRT300N wireless router. My goal was to have the router assign IPv4 addresses automatically and verify that PC2 could reach the gateway and both peers.

[Download the Packet Tracer lab (.pkt)](https://github.com/emmanueldimuka2-wq/Cisco-Packet-Tracer-DHCP-LAB/raw/refs/heads/main/CISCO%20PACKET%20TRACCER%20%20PRACTICE%20LABS/Cisco_Packet_Tracer_DHCP_Lab.pkt) and open it in Cisco Packet Tracer.

![Three wired PCs connected to the WRT300N](screenshots/topology.webp)

## Network settings

| Setting | Value |
| --- | --- |
| LAN | 192.168.5.0/24 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.5.1 |
| PC2 FastEthernet0 | 192.168.5.102 |

## Reproduce the lab

1. Connect PC0, PC1 and PC2 to separate LAN ports using copper straight-through cables.
2. In the router GUI, set the LAN address to 192.168.5.1 with the mask above. Enable DHCP and save the settings. An example pool is 192.168.5.100 through 192.168.5.149.
3. On each PC, open Desktop → IP Configuration and select DHCP. Run `ipconfig` to check that each PC has a unique address and the same gateway.
4. From PC2, ping the gateway and the other two addresses. Substitute the actual leases if they differ from mine.

## Results from PC2

| Command | Replies | Packet loss | Average round trip |
| --- | ---: | ---: | ---: |
| `ping 192.168.5.1` | 4/4 | 0% | 3 ms |
| `ping 192.168.5.103` | 4/4 | 0% | 2 ms |
| `ping 192.168.5.100` | 4/4 | 0% | 0 ms |

All 12 requests received replies. The [PC2 configuration](screenshots/pc2.png) and [ping results](screenshots/pings.png) confirm local connectivity. To verify automatic assignment separately, compare each PC’s address with the router’s DHCP client table.
