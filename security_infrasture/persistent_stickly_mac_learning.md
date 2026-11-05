## Persistent (Sticky) MAC Learning

**Definition:**

Persistent (Sticky) MAC Learning is a feature of switch port security that allows a switch to automatically learn a device's MAC address and associate it with a specific switch interface.

The learned MAC address is automatically added to the running configuration as a secure MAC address.

### How Does It Work?

1. Enable port security on a switch interface.
2. A device connects to that interface.
3. The switch automatically learns the device's MAC address.
4. The switch associates the MAC address with that specific interface.
5. The learned MAC address is added to the running configuration.

### Example

| Switch Port | Connected Device | MAC Address       |
| ----------- | ---------------- | ----------------- |
| Fa0/1       | PC1              | AA:AA:AA:AA:AA:01 |
| Fa0/2       | PC2              | BB:BB:BB:BB:BB:02 |
| Fa0/3       | PC3              | CC:CC:CC:CC:CC:03 |

If PC1 connects to Fa0/1, the switch automatically learns its MAC address and associates it with Fa0/1.

### Cisco IOS Configuration

```bash
enable
configure terminal

interface fastEthernet 0/1

switchport mode access
switchport port-security
switchport port-security mac-address sticky

end
copy running-config startup-config
```
