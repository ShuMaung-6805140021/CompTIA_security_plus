# Device Logs

**Device Logs** are records produced by network and infrastructure devices. They provide information about device activities, network traffic, security events, and operational status.

## Examples of Devices That Generate Device Logs

| Device                     | What It Does                                                                      |
| -------------------------- | --------------------------------------------------------------------------------- |
| **Switches**               | Connect devices within a local network (LAN) and forward network traffic          |
| **Routers**                | Connect different networks and route data between them                            |
| **Firewalls**              | Monitor and control incoming and outgoing network traffic based on security rules |
| **Wireless Access Points** | Allow wireless devices to connect to a network                                    |
| **Load Balancers**         | Distribute network traffic across multiple servers                                |
| **Storage Arrays**         | Provide centralized data storage and manage access to stored data                 |

## Practical Examples

### 1. Switch

A switch detects a port going down:

```plaintext id="h8q3md"
Device: Switch01
Event: Interface Status Changed
Interface: GigabitEthernet0/1
Status: Down
Time: 09:00 AM
```

### 2. Router

A router records a routing change:

```plaintext id="x5k2nz"
Device: Router01
Event: Routing Table Changed
Route: 192.168.2.0/24
Time: 09:15 AM
```

### 3. Firewall

A firewall blocks suspicious network traffic:

```plaintext id="b7v4qp"
Device: Firewall01
Event: Traffic Blocked
Source IP: 192.168.1.50
Destination IP: 10.0.0.10
Time: 09:30 AM
Action: Blocked
```

### 4. Wireless Access Point

A wireless access point records a device connection:

```plaintext id="n6w9rs"
Device: AccessPoint01
Event: Wireless Client Connected
Client MAC: AA:BB:CC:DD:EE:FF
Time: 10:00 AM
Status: Connected
```

### 5. Load Balancer

A load balancer records a server becoming unavailable:

```plaintext id="c3m8yf"
Device: LoadBalancer01
Event: Backend Server Unavailable
Server: WebServer02
Time: 10:30 AM
Status: Unhealthy
```

### 6. Storage Array

A storage array reports a disk failure:

```plaintext id="q2z5vk"
Device: StorageArray01
Event: Disk Failure
Disk: Disk03
Time: 11:00 AM
Status: Failed
```

## Remember for Exams

**Device Logs = Network and Infrastructure Devices**

- **Switches** = Connect devices in a LAN.
- **Routers** = Connect different networks.
- **Firewalls** = Filter network traffic.
- **Wireless Access Points** = Provide Wi-Fi connectivity.
- **Load Balancers** = Distribute traffic across servers.
- **Storage Arrays** = Store and manage data.

**Easy way to remember:** Device Logs help answer:

- **WHICH** device generated the event?
- **WHAT** happened to the device?
- **WHEN** did it happen?
- **WHAT** was the device's status or action?
