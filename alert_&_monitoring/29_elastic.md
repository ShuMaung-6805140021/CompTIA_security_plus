# Elastic Security – Cybersecurity (SIEM)

**Elastic Security** is a security platform developed by Elastic. It helps organizations detect, investigate, and respond to cyber threats by collecting and analyzing security data from endpoints, networks, cloud services, and servers.

It is built on **Elasticsearch** and **Kibana** and provides SIEM, XDR, endpoint security, and security automation capabilities. It is commonly used by **SOC (Security Operations Center) analysts** to monitor security events and investigate suspicious activities.

## 1. What Is Elastic Security Used For?

- **Log Collection:** Collect security logs from servers, firewalls, endpoints, and applications.
- **Threat Detection:** Identify potential threats such as malware, brute-force attacks, and unauthorized access.
- **Event Correlation:** Connect related security events to identify suspicious patterns.
- **Real-Time Monitoring:** Monitor security activities across an organization's environment.
- **Incident Investigation:** Help SOC analysts investigate suspicious activities.
- **Endpoint Protection:** Detect and prevent malware, ransomware, and malicious behavior on computers.
- **Threat Hunting:** Search for hidden threats that may not have triggered security alerts.
- **Alert Generation:** Generate alerts when detection rules identify suspicious activities.

## 2. How Does Elastic Security Work?

### 1. Data Sources

- Firewalls
- Servers
- Endpoints
- Cloud services
- Network devices
- Applications

### 2. Data Collection

- Elastic Agent collects logs, metrics, and security data from monitored systems.
- Integrations help collect data from different technologies.

### 3. Data Storage and Analysis

- Elasticsearch stores and indexes collected data.
- Kibana provides an interface to search, analyze, and visualize security data.

### 4. Threat Detection

- Detection rules identify suspicious activities.
- Machine learning can help identify unusual behavior.

### 5. Alerts and Investigation

- Elastic Security generates alerts when detection rules are triggered.
- SOC analysts investigate alerts and respond to potential threats.

## 3. Important Elastic Security Components

| Component        | Purpose                                                                         |
| ---------------- | ------------------------------------------------------------------------------- |
| Elasticsearch    | Stores, indexes, searches, and analyzes security data                           |
| Kibana           | Provides a graphical interface for monitoring and investigating security events |
| Elastic Agent    | Collects logs and security data from endpoints and other systems                |
| Fleet            | Centrally manages Elastic Agents and their policies                             |
| Elastic Defend   | Provides endpoint protection and threat detection                               |
| Detection Engine | Evaluates detection rules and generates security alerts                         |
| Elastic Security | Provides SIEM, endpoint security, investigation, and response capabilities      |

## 4. Practical Example: Detecting a Brute-Force Attack

Imagine an attacker tries to guess an employee's password.

1. **Failed Login Attempts**
   - A server records 20 failed login attempts from the same IP address within one minute.

2. **Data Collection**
   - Elastic Agent collects authentication logs from the server.

3. **Data Analysis**
   - Elasticsearch stores and indexes the collected logs.

4. **Threat Detection**
   - Elastic Security uses a detection rule to identify repeated failed login attempts from the same IP address.

5. **Alert Generation**
   - Elastic Security generates an alert when the rule's conditions are met.

6. **SOC Investigation**
   - A SOC analyst investigates the source IP address, affected account, and related activities.

_Note: Generating an alert indicates suspicious activity, not necessarily a successful attack._

## 5. Elastic Security vs Splunk vs IBM QRadar vs ArcSight

| Feature         | Elastic Security                              | Splunk                                         | IBM QRadar                                | ArcSight                               |
| --------------- | --------------------------------------------- | ---------------------------------------------- | ----------------------------------------- | -------------------------------------- |
| Category        | SIEM, XDR, endpoint security                  | Data analytics platform with SIEM capabilities | SIEM                                      | SIEM                                   |
| Main Purpose    | Threat detection, investigation, and response | Log analysis and security monitoring           | Event correlation and security monitoring | Event correlation and threat detection |
| Main Technology | Elasticsearch and Kibana                      | Splunk Platform                                | QRadar                                    | ArcSight ESM                           |
| Query Language  | ES\|QL, KQL                                   | SPL                                            | AQL                                       | Product-specific search capabilities   |
| Common Use      | Security monitoring and threat hunting        | Log analysis and SIEM                          | Enterprise security monitoring            | Enterprise security monitoring         |

## 6. Important Terms to Remember

- **SIEM:** A platform that collects, analyzes, and correlates security logs and events.
- **XDR:** Extended Detection and Response. It collects and correlates security data across multiple layers, such as endpoints, networks, and cloud environments.
- **Elasticsearch:** A search and analytics engine used to store, index, and search large amounts of data.
- **Kibana:** A visualization and data analysis interface used with Elasticsearch.
- **Elastic Agent:** Software installed on systems to collect and forward monitoring and security data.
- **Fleet:** A tool used to centrally manage Elastic Agents.
- **Elastic Defend:** An endpoint security solution that detects and prevents malicious activities.
- **Detection Rule:** A predefined condition used to identify suspicious activities.
- **Threat Hunting:** Proactively searching for hidden threats within an organization's systems and network.
- **SOC Analyst:** A cybersecurity professional who monitors, investigates, and responds to security alerts.
