# **SNMP – Cybersecurity (Network Monitoring)**

**SNMP (Simple Network Management Protocol)** is a network protocol used to monitor and manage network devices such as routers, switches, servers, printers, and firewalls.

It allows network administrators to collect information about device performance, monitor network activity, detect problems, and manage network infrastructure.

SNMP is commonly used in **Network Monitoring Systems (NMS)** to monitor the health and performance of network devices.

## **1. What Is SNMP Used For?**

- **Device Monitoring:** Monitor routers, switches, servers, and other network devices.
- **Performance Monitoring:** Check CPU utilization, memory usage, and bandwidth consumption.
- **Network Management:** Monitor and manage network devices remotely.
- **Fault Detection:** Identify device failures, interface errors, and connectivity problems.
- **Traffic Monitoring:** Monitor network interface traffic and data transmission.
- **Alert Generation:** Receive notifications when network devices experience problems.
- **Availability Monitoring:** Check whether network devices are operational.

## **2. How Does SNMP Work?**

SNMP uses a manager-agent architecture to monitor network devices.

### **1. SNMP Manager**

- The central monitoring system.
- Sends requests to network devices.
- Collects and displays monitoring information.

### **2. SNMP Agent**

- Software running on a monitored network device.
- Collects information about the device.
- Responds to requests from the SNMP Manager.
- Can send notifications to the manager.

### **3. MIB (Management Information Base)**

- A database structure that defines information available for monitoring.
- Contains managed objects such as CPU utilization, interface status, and network traffic.

### **4. OID (Object Identifier)**

- A unique identifier used to identify a specific object in the MIB.
- Helps the SNMP Manager request specific information from a device.

### **SNMP Workflow Summary**

1. **SNMP Manager:** Sends a request to a network device.
2. **SNMP Agent:** Receives and processes the request.
3. **MIB:** Provides the requested device information.
4. **SNMP Agent:** Sends the information back to the manager.
5. **SNMP Manager:** Displays the collected information for network administrators.

## **3. Important SNMP Components**

| Component    | Purpose                                                           |
| ------------ | ----------------------------------------------------------------- |
| SNMP Manager | Monitors and manages network devices                              |
| SNMP Agent   | Collects device information and responds to manager requests      |
| MIB          | Defines the information that can be monitored                     |
| OID          | Identifies a specific object in the MIB                           |
| SNMP Trap    | Notification sent by an agent to the manager when an event occurs |

## **4. SNMP Operations**

| Operation | Purpose                                                   |
| --------- | --------------------------------------------------------- |
| GET       | Requests information from an SNMP agent                   |
| GET-NEXT  | Retrieves the next object in the MIB                      |
| GET-BULK  | Retrieves multiple values efficiently                     |
| SET       | Changes a managed object's value                          |
| RESPONSE  | Sends requested information back to the manager           |
| TRAP      | Sends an event notification without waiting for a request |
| INFORM    | Sends a notification that requires acknowledgment         |

## **5. SNMP Ports**

SNMP commonly uses UDP for communication.

| Port    | Protocol         | Purpose                                         |
| ------- | ---------------- | ----------------------------------------------- |
| UDP 161 | SNMP             | Used for SNMP requests and responses            |
| UDP 162 | SNMP Trap/Inform | Used for notifications sent to the SNMP Manager |

**Remember:**

- Port 161 = SNMP requests and responses.
- Port 162 = SNMP notifications.

## **6. SNMP Versions**

| Version | Description                                                                                                      |
| ------- | ---------------------------------------------------------------------------------------------------------------- |
| SNMPv1  | Original version with basic monitoring functionality; uses community strings without encryption                  |
| SNMPv2c | Improved performance and introduced operations such as GET-BULK; still uses community strings without encryption |
| SNMPv3  | Provides authentication, encryption, and message integrity                                                       |

Security Tip

**SNMPv3 is recommended** because it provides stronger security features than SNMPv1 and SNMPv2c.

## **7. Practical Example: Monitoring a Network Switch**

Imagine a company has a network switch connecting 30 computers.

A network administrator wants to monitor the switch's CPU utilization and interface status.

1\. **SNMP Request**

- The SNMP Manager sends a request to the switch.

2\. **SNMP Agent**

- The SNMP Agent running on the switch receives the request.

3\. **Information Retrieval**

- The agent retrieves the requested information from the MIB.

4\. **Response**

- The agent sends the CPU utilization and interface status back to the manager.

5\. **Monitoring**

- The administrator views the information through a network monitoring dashboard.

For example, if CPU utilization reaches 95%, the monitoring system can notify the administrator.

## **8. SNMP vs Syslog vs NetFlow**

| Feature      | SNMP                               | Syslog                          | NetFlow                                          |
| ------------ | ---------------------------------- | ------------------------------- | ------------------------------------------------ |
| Main Purpose | Monitor and manage network devices | Collect system and network logs | Monitor network traffic flows                    |
| Information  | CPU, memory, interface status      | Events, errors, warnings        | Source IP, destination IP, ports, traffic volume |
| Common Use   | Device health monitoring           | Log monitoring                  | Traffic analysis                                 |
| Common Port  | UDP 161, 162                       | UDP 514 (traditional Syslog)    | Depends on configuration; commonly UDP 2055      |

## **9. Important Terms to Remember**

- **SNMP:** Protocol used to monitor and manage network devices.
- **SNMP Manager:** Central system that monitors network devices.
- **SNMP Agent:** Software running on a device that provides monitoring information.
- **MIB:** Management Information Base; defines information that can be monitored.
- **OID:** Object Identifier; identifies a specific object in an SNMP MIB.
- **SNMP Trap:** Notification sent by an agent to the manager when an event occurs.
- **GET:** SNMP operation used to request information.
- **SET:** SNMP operation used to modify a managed object's value.
- **UDP 161:** Port commonly used for SNMP requests and responses.
- **UDP 162:** Port commonly used for SNMP notifications.
