# Agentless Monitoring

## 1. What is Agentless Monitoring?

**Agentless Monitoring** is a monitoring approach that collects information from endpoints, servers, and network devices **without installing a dedicated monitoring agent** on each monitored system.

Instead, it uses existing protocols and remote management services to collect system information, logs, and performance data.

**Examples of monitored systems:**

- Windows Servers
- Linux Servers
- Network switches
- Routers
- Firewalls
- Employee computers

## 2. How It Works

1. A centralized monitoring system connects to a remote device.
2. It uses existing protocols or services to request information.
3. The remote device provides system information, logs, or performance data.
4. The monitoring system analyzes the collected data.
5. If suspicious activity or abnormal behavior is detected, an alert is generated.

## 3. Examples of Agentless Monitoring

| Protocol / Technology | Purpose                                                    |
| --------------------- | ---------------------------------------------------------- |
| SNMP                  | Monitors network devices such as routers and switches      |
| WMI                   | Collects Windows system information remotely               |
| SSH                   | Remotely accesses Linux systems to collect information     |
| Syslog                | Transmits system and security logs to a centralized server |
| WinRM                 | Enables remote Windows management                          |

### Example: Agentless Monitoring with SNMP

Imagine an organization wants to monitor 20 network switches.

- The administrator configures SNMP on the switches.
- A centralized monitoring system communicates with the switches using SNMP.
- It collects information such as CPU usage, memory usage, and network traffic.
- The monitoring system analyzes the collected information.
- If a switch experiences unusually high CPU usage, an alert can be generated.

## 4. Agent-Based vs. Agentless Monitoring

| Feature            | Agent-Based                   | Agentless                            |
| ------------------ | ----------------------------- | ------------------------------------ |
| Installation       | Requires an agent             | No dedicated agent installation      |
| Data collection    | Local agent collects data     | Remote collection                    |
| Network dependency | Agent sends data over network | Remote connection required           |
| Resource usage     | Uses endpoint resources       | Less endpoint overhead               |
| Management         | Requires agent maintenance    | Requires remote access configuration |
| Example            | Splunk Universal Forwarder    | SNMP, WMI, SSH                       |

## 5. Advantages and Disadvantages

| Advantages                            | Disadvantages                                 |
| ------------------------------------- | --------------------------------------------- |
| No dedicated agent installation       | Depends on network connectivity               |
| Easier deployment across many devices | May provide less detailed endpoint visibility |
| Less endpoint resource consumption    | Requires remote access permissions            |
| Centralized management                | Credentials and remote access must be secured |

## 6. Important Security+ Exam Points

| Term                 | Meaning                                                      |
| -------------------- | ------------------------------------------------------------ |
| Agentless Monitoring | Collects monitoring data without installing dedicated agents |
| SNMP                 | Monitors and manages network devices                         |
| WMI                  | Provides remote Windows system management and information    |
| SSH                  | Provides secure remote command-line access                   |
| Syslog               | Collects and forwards system logs                            |
| WinRM                | Supports remote Windows administration                       |
| SIEM                 | Collects and analyzes security logs                          |
| Alerting             | Notifies security teams about suspicious events              |

## 7. Practice Exam Question

**Question:**

A security administrator wants to monitor CPU usage, memory usage, and network traffic across 50 network switches. The administrator does not want to install additional monitoring software on each switch.

Which technology would be the MOST appropriate?

A. Splunk Universal Forwarder  
B. SNMP  
C. Endpoint Detection and Response (EDR) agent  
D. Host-based intrusion detection system (HIDS)

**Correct Answer: B. SNMP**

**Explanation:**

SNMP allows centralized monitoring systems to collect information from network devices without installing a dedicated monitoring agent on each device.

## 8. Quick Revision

**Remember for CompTIA Security+ SY0-701:**

- **Agent-Based:** Install an agent on the monitored device.
- **Agentless:** Collect information remotely without installing a dedicated agent.
- **SNMP:** Monitor routers and switches.
- **WMI:** Remotely collect Windows system information.
- **SSH:** Securely access Linux systems remotely.
- **Syslog:** Forward system logs to a centralized server.

**Exam Tip:**

If a question mentions monitoring multiple devices without installing software on each device, think about **Agentless Monitoring**.

If it mentions installing a lightweight program on endpoints to collect and forward logs, think about **Agent-Based Monitoring**.
