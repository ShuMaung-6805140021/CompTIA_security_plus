# Screened Subnet (Dual-Homed Host)

## Definition

A dual-homed host is a computer or server with two network
interfaces (NICs) connected to two different networks.

It acts as a security barrier between external untrusted
networks and internal trusted networks.

## How It Works

1. NIC 1 connects to the external network (Internet).
2. NIC 2 connects to the internal network (Company LAN).
3. Incoming traffic reaches the external interface.
4. Firewall rules inspect and filter the traffic.
5. Only authorized traffic is allowed through approved
   services or proxy applications.

## Security Benefits

- Network isolation
- Access control
- Traffic filtering
- Reduced exposure of internal systems

## Important Terms

- Dual-homed host: A host with two network interfaces.
- Bastion host: A hardened system designed to withstand
  attacks from an untrusted network.
- NIC: Network Interface Card.
- IP forwarding: Allows packets to pass between network
  interfaces.

Important:
IP forwarding is normally disabled on a traditional
dual-homed bastion host.
