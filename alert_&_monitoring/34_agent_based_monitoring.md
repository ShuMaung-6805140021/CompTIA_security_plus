# Agent-Based Monitoring

## 1. What is Agent-Based Monitoring?

**Agent-Based Monitoring** is a monitoring approach in which a small software program called an **agent** is installed directly on the endpoint or system being monitored.

The agent collects information and sends it to a centralized monitoring platform for analysis.

**Examples of monitored systems:**

- Windows Server
- Linux Server
- Employee computers
- Network endpoints

### How It Works

1. Install a monitoring agent on an endpoint.
2. The agent collects system activities and security logs.
3. The agent forwards collected data to a centralized monitoring server or SIEM.
4. The SIEM analyzes the collected data.
5. If suspicious activity is detected, an alert is generated.

## 2. Example: Agent-Based Monitoring with Splunk

Imagine an organization uses Splunk to monitor 100 Windows computers.

- Install **Splunk Universal Forwarder** on each computer.
- The forwarder collects Windows Event Logs.
- It sends the logs to Splunk Enterprise.
- Splunk analyzes the events.
- If multiple failed login attempts occur, Splunk can generate an alert.

**Key Point:** Splunk Universal Forwarder acts as an agent that collects and forwards data to a centralized Splunk deployment.

## 3. Agent-Based vs. Agentless Monitoring

| Feature            | Agent-Based                   | Agentless                       |
| ------------------ | ----------------------------- | ------------------------------- |
| Installation       | Requires an agent             | No dedicated agent installation |
| Data collection    | Local agent collects data     | Remote collection               |
| Network dependency | Agent sends data over network | Remote connection required      |
| Resource usage     | Uses endpoint resources       | Less endpoint overhead          |
| Example            | Splunk Universal Forwarder    | SNMP, WMI, remote syslog        |

## 4. Advantages and Disadvantages

| Advantages                       | Disadvantages                       |
| -------------------------------- | ----------------------------------- |
| Detailed endpoint monitoring     | Requires installation               |
| Can collect local logs           | Consumes system resources           |
| Can monitor systems continuously | Requires agent maintenance          |
| Useful for endpoint security     | Can be difficult to manage at scale |

## 5. Important Security+ Exam Points

| Term                   | Meaning                                                    |
| ---------------------- | ---------------------------------------------------------- |
| Agent-Based Monitoring | Uses installed software agents to collect monitoring data  |
| Agentless Monitoring   | Collects data remotely without installing dedicated agents |
| SIEM                   | Collects and analyzes security logs                        |
| Log Aggregation        | Collects logs from multiple sources into one location      |
| Alerting               | Notifies security teams about suspicious events            |
| Event Correlation      | Connects related events to identify suspicious patterns    |
| Log Forwarder          | Sends collected logs to a centralized system               |

## 6. Practice Exam Question

**Question:**

A security administrator wants to collect Windows Event Logs from 500 employee computers and forward them to a centralized SIEM. The administrator wants a lightweight program installed on each endpoint to collect and forward logs.

Which solution should be used?

A. SNMP  
B. Splunk Universal Forwarder  
C. Port mirroring  
D. Packet filtering

**Correct Answer: B. Splunk Universal Forwarder**

**Explanation:**

Splunk Universal Forwarder is an agent that collects data from endpoints and forwards it to a centralized Splunk deployment.

## 7. Practical Learning Recommendation

Practice configuring a Splunk Universal Forwarder on a Windows machine and forwarding its Windows Event Logs to Splunk.

This will help you understand agent-based monitoring practically.

---

**Exam Tip:** Remember the difference between agent-based and agentless monitoring, the purpose of a SIEM, and how log forwarders collect and transmit security data.
