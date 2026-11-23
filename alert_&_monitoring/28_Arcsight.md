# ArcSight

**ArcSight** is a Security Information and Event Management (SIEM) platform developed by OpenText. It helps organizations collect, monitor, analyze, and correlate security logs and events from different systems to detect potential cyber threats.

It is commonly used by **SOC (Security Operations Center) analysts** to monitor security activities, investigate suspicious behavior, and respond to security incidents.

## 1. What is ArcSight Used For?

- **Log Collection:** Collect logs from servers, firewalls, routers, endpoints, and applications.
- **Event Correlation:** Connect related security events to identify suspicious patterns.
- **Threat Detection:** Detect potential attacks such as brute-force attacks, malware activity, and unauthorized access.
- **Real-Time Monitoring:** Monitor security events as they happen.
- **Incident Investigation:** Help security analysts investigate suspicious activities.
- **Alert Generation:** Generate alerts when predefined security rules are triggered.

## 2. How Does ArcSight Work?

1. **Data Sources**
   - Firewalls
   - Servers
   - Endpoints
   - Applications
   - IDS/IPS

2. **Data Collection**
   - ArcSight SmartConnectors collect and normalize security events.

3. **Event Processing and Correlation**
   - Analyze events and identify suspicious patterns.

4. **Alerts and Investigation**
   - SOC analysts investigate alerts and take appropriate action.

## 3. Important ArcSight Components

| Component                | Purpose                                                                                      |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| ArcSight SmartConnectors | Collect and normalize logs from different devices                                            |
| ArcSight Manager         | Processes events, applies correlation rules, and manages security events                     |
| ArcSight Logger          | Stores and searches security event data                                                      |
| ArcSight Console         | Provides an interface for monitoring and managing security events                            |
| ArcSight ESM             | Enterprise Security Management platform for real-time event correlation and threat detection |

_Note: Specific components and product names can vary across ArcSight versions and deployments._

## 4. Practical Example: Detecting a Brute-Force Attack

Imagine an attacker tries to guess an employee's password.

1. **Failed Login Attempts**
   - A server records 20 failed login attempts from the same IP address within one minute.

2. **Log Collection**
   - ArcSight SmartConnectors collect the authentication logs.

3. **Event Correlation**
   - ArcSight identifies multiple failed login attempts from the same source IP address.

4. **Alert Generation**
   - ArcSight triggers a security alert based on its configured correlation rule.

5. **SOC Investigation**
   - A SOC analyst investigates the source IP, affected account, and other related activities.

## 5. ArcSight vs Splunk vs IBM QRadar

| Feature        | ArcSight                               | Splunk                                           | IBM QRadar                                |
| -------------- | -------------------------------------- | ------------------------------------------------ | ----------------------------------------- |
| Category       | SIEM                                   | Data analytics platform with SIEM capabilities   | SIEM                                      |
| Main Purpose   | Event correlation and threat detection | Log analysis, searching, and security monitoring | Event correlation and security monitoring |
| Query Language | Product-specific search capabilities   | SPL                                              | AQL                                       |
| Common Use     | Enterprise security monitoring         | Log analysis and SIEM                            | Enterprise security monitoring            |

## 6. Important Terms to Remember

- **SIEM:** A platform that collects, analyzes, and correlates security logs and events.
- **SmartConnector:** An ArcSight component that collects and normalizes event data.
- **Event Correlation:** Connecting multiple related events to identify suspicious activities.
- **Correlation Rule:** A predefined condition used to detect specific patterns of security events.
- **SOC Analyst:** A cybersecurity professional who monitors, investigates, and responds to security alerts.
