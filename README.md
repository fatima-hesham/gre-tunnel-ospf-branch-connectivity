# GRE Tunnel Between Two Branch Offices

## About this project

I built this network in Cisco Packet Tracer to connect two office LANs through a GRE tunnel.

Each office has its own router and ISP connection. R1 and R2 use GRE to create a tunnel across the service provider network, allowing the two office networks to communicate.

## Topology

![Network topology](topology.webp)

## IP Addressing

| Device / Interface | IP Address |
|---|---|
| PC1 | `192.168.1.100/24` |
| R1 G0/0 | `192.168.1.1/24` |
| R1 S0/3/0 | `100.0.0.2/30` |
| SPR1 S0/3/1 | `100.0.0.1/30` |
| SPR1 S0/3/0 | `10.0.1.1/30` |
| SPR2 S0/3/0 | `10.0.1.2/30` |
| SPR2 S0/3/1 | `200.0.0.1/30` |
| R2 S0/3/0 | `200.0.0.2/30` |
| R2 G0/0 | `192.168.2.1/24` |
| PC2 | `192.168.2.100/24` |
| R1 Tunnel0 | `192.168.3.1/30` |
| R2 Tunnel0 | `192.168.3.2/30` |

**Default gateways:**
- PC1: `192.168.1.1`
- PC2: `192.168.2.1`

## What I configured

- A GRE tunnel between R1 and R2.
- OSPF (Area 0) on the ISP routers to handle routing across the service provider network.
- A default static route on each branch router pointing to its local ISP:
  - R1: `ip route 0.0.0.0 0.0.0.0 100.0.0.1`
  - R2: `ip route 0.0.0.0 0.0.0.0 200.0.0.1`
- OSPF (Area 0) on R1 and R2 over the GRE tunnel to exchange routes between the office LANs.
- Passive interfaces on the LAN side of R1 and R2.

## Router Configurations

The `configs` folder contains the configurations for:

- `R1.txt` — Office 1 router
- `R2.txt` — Office 2 router
- `SPR1.txt` — ISP router 1
- `SPR2.txt` — ISP router 2

## Testing

I used these commands to check the tunnel and routing:

```bash
show ip interface brief
show ip route
show interfaces tunnel 0
show ip ospf neighbor
```

The OSPF neighbor between R1 and R2 reached the **FULL** state over Tunnel0. R2's routing table also showed the route to `192.168.1.0/24` learned through OSPF.

To test connectivity between the two office PCs:

```bash
PC1> ping 192.168.2.100
PC2> ping 192.168.1.100
```

## What I learned

- Configuring a GRE tunnel between two routers.
- Using default static routes to reach remote tunnel endpoints.
- Running OSPF over a GRE tunnel.
- Using OSPF across an ISP network.
- Checking tunnel status, OSPF neighbors, and routing tables.
