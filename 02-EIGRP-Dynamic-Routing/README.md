# EIGRP routing between two LANs

[Download the Packet Tracer simulation](./EIGRP.pkt?raw=true)

I connected two LANs using Cisco 2911 routers and EIGRP autonomous system 100. Each router learned the opposite LAN dynamically. I checked the route in both directions, then traced traffic from PC0 to PC1.

## Topology

```mermaid
flowchart TD
  A[PC0] --- B[Switch0]
  B ---|192.168.30.0/24| C[Router0]
  C ---|10.10.10.0/30| D[Router1]
  D ---|192.168.40.0/24| E[Switch1]
  E --- F[PC1]
```

| Device | Interface | IPv4 address | Default gateway |
|---|---|---|---|
| PC0 | Fa0 | 192.168.30.10/24 | 192.168.30.1 |
| Router0 | Gi0/0 | 192.168.30.1/24 | — |
| Router0 | Gi0/1 | 10.10.10.1/30 | — |
| Router1 | Gi0/1 | 10.10.10.2/30 | — |
| Router1 | Gi0/0 | 192.168.40.1/24 | — |
| PC1 | Fa0 | 192.168.40.10/24 | 192.168.40.1 |

The /30 link provides two usable addresses, one for each router. Each PC sends traffic for the other LAN to its local router.

## Verify the routes

Open the simulation in Cisco Packet Tracer. On each router, open **CLI**, press Enter, and run `enable`.

| Command | What to check |
|---|---|
| `show ip interface brief` | Gi0/0 and Gi0/1 are both up/up. |
| `show ip protocols` | Both routers use EIGRP 100 with automatic summarization disabled. |
| `show ip eigrp neighbors` | Each router sees the other on Gi0/1. Both queues showed zero pending packets. |
| `show ip route` | A D marks the remote LAN learned through EIGRP. |

| Router | Learned prefix | Next hop | Evidence |
|---|---|---|---|
| Router0 | 192.168.40.0/24 | 10.10.10.2 | [Routes](screenshots/r0-routes.png) · [Neighbor](screenshots/r0-peer.png) |
| Router1 | 192.168.30.0/24 | 10.10.10.1 | [Routes](screenshots/r1-routes.png) · [Neighbor](screenshots/r1-peer.png) |

Both routes showed `[90/28416]`. The first number is the administrative distance of an internal EIGRP route. The second is the path metric. Router1's route back to PC0's subnet lets replies return.

## Test from PC0

Open **Desktop → Command Prompt** on PC0.

```text
ping 192.168.40.10
tracert 192.168.40.10
```

The first ping request timed out. Three replies returned in 1 ms or less, giving 25% loss across four requests. Initial ARP resolution could explain the timeout. The cause was not confirmed.

The trace reached Router0 (192.168.30.1), Router1 (10.10.10.2), then PC1 (192.168.40.10). The switches forward Ethernet frames without decrementing the IP time to live, so they do not appear as hops.

![PC0 ping results and three-hop trace to PC1](screenshots/connectivity.png)

### Repeat ping

I repeated the ping from PC0 to 192.168.40.10. All four requests received replies (0% loss). Round-trip times ranged from 3 to 15 ms and averaged 9 ms. The initial timeout did not recur during this test.

![PC0 received all four replies from PC1](screenshots/repeat-ping.png)
