1. Definition

- CAM (Content Addressable Memory) Table is a table stored in a network switch that contains MAC address information and the corresponding switch ports where those MAC addresses were learned.

- Its main purpose is to help a switch identify which port to use when forwarding Ethernet frames to a specific destination MAC address.

2. How Does a CAM Table Work?
   A switch uses the CAM table to learn which devices are connected to its ports.
   1. A device sends an Ethernet frame to the switch.
   2. The switch examines the frame's source MAC address.
   3. The switch learns the source MAC address and associates it with the incoming port.
   4. The switch stores this information in its CAM table.
   5. When another frame arrives, the switch checks the destination MAC address against the CAM table.
   6. The switch forwards the frame through the corresponding port if a matching entry exists.

3. Example of a CAM Table
   Imagine a switch connects three computers.
   | MAC Address | Switch Port | VLAN |
   |---|---|---|
   | AA:AA:AA:AA:AA:01 | Fa0/1 | 10 |
   | BB:BB:BB:BB:BB:02 | Fa0/2 | 10 |
   | CC:CC:CC:CC:CC:03 | Fa0/3 | 20 |

## Explanation:

- MAC address AA:AA:AA:AA:AA:01 is learned on port Fa0/1.
- MAC address BB:BB:BB:BB:BB:02 is learned on port Fa0/2.
- MAC address CC:CC:CC:CC:CC:03 is learned on port Fa0/3.

If a frame arrives with destination MAC address BB:BB:BB:BB:BB:02, the switch checks its CAM table and forwards the frame through Fa0/2 (assuming the entry is valid and forwarding conditions permit it).
