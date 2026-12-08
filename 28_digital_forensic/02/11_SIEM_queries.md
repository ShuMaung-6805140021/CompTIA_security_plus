# SIEM Queries (Security Information and Event Management)

**SIEM Queries** are commands or search expressions used by security analysts to search, filter, analyze, and correlate security logs collected from different sources.

SOC analysts use SIEM queries to identify suspicious activities, detect cyberattacks, investigate security incidents, and monitor network activity.

Examples of SIEM platforms include:

- Splunk
- IBM QRadar
- Microsoft Sentinel
- Elastic Security
- Google Security Operations

## 1. Why Are SIEM Queries Important?

Examples:

- **Threat Detection:** Identify suspicious activities and potential cyberattacks.
- **Log Analysis:** Search through large volumes of security logs.
- **Incident Investigation:** Find evidence related to security incidents.
- **Threat Hunting:** Search proactively for hidden threats.
- **Event Correlation:** Connect related security events from different sources.
- **Alert Generation:** Identify activities that match suspicious behavior patterns.

## 2. Common SIEM Query Techniques

### 1. Filtering

Filtering allows analysts to search for specific events based on conditions.

**Example (Splunk SPL):**

```spl
index=security status=failed
```

This searches for failed authentication events in the security index.

### 2. Searching by IP Address

Analysts can search for activities associated with a particular IP address.

**Example:**

```spl
index=security src_ip="192.168.1.10"
```

This searches for security events originating from `192.168.1.10`.

### 3. Counting Events

Analysts can count how many times a particular event occurs.

**Example:**

```spl
index=security status=failed
| stats count by user
```

This counts failed login attempts for each user.

### 4. Event Correlation

Event correlation connects related events to identify suspicious patterns.

**Example:**

```spl
index=security
| stats count by src_ip, status
```

This groups security events by source IP address and status.

### 5. Time-Based Searching

Analysts can search for security events within a specific time period.

**Example:**

```spl
index=security earliest=-24h
```

This searches security events from the last 24 hours.

## 3. Practical Cybersecurity Example

Imagine an attacker attempts to access an employee's account using multiple passwords.

A SOC analyst investigates using Splunk.

**Raw authentication logs:**

```plaintext
10:30:00 user=admin src_ip=192.168.1.10 status=failed
10:30:05 user=admin src_ip=192.168.1.10 status=failed
10:30:10 user=admin src_ip=192.168.1.10 status=failed
10:30:15 user=admin src_ip=192.168.1.10 status=failed
10:30:20 user=admin src_ip=192.168.1.10 status=success
```

**Splunk query:**

```spl
index=security status=failed
| stats count by user, src_ip
| where count >= 4
```

**Expected result:**

| User  | Source IP    | Failed Attempts |
| ----- | ------------ | --------------: |
| admin | 192.168.1.10 |               4 |

The SOC analyst can investigate whether this activity indicates a possible brute-force attack followed by a successful login.

## 4. Useful Splunk SPL Commands

| SPL Command | Purpose                                   |
| ----------- | ----------------------------------------- |
| `search`    | Search for specific events.               |
| `where`     | Filter events based on conditions.        |
| `stats`     | Calculate statistics and group events.    |
| `count`     | Count events.                             |
| `table`     | Display selected fields in a table.       |
| `sort`      | Sort search results.                      |
| `dedup`     | Remove duplicate results based on fields. |
| `timechart` | Visualize events over time.               |
| `eval`      | Create or calculate fields.               |

## 5. Practical SIEM Query Examples

**Example 1: Find failed login attempts**

```spl
index=security status=failed
```

**Example 2: Find successful logins**

```spl
index=security status=success
```

**Example 3: Count failed login attempts by IP**

```spl
index=security status=failed
| stats count by src_ip
```

**Example 4: Find users with more than five failed login attempts**

```spl
index=security status=failed
| stats count by user
| where count > 5
```

**Example 5: Display only important fields**

```spl
index=security
| table _time user src_ip status
```

## 6. Comparison: Log Parsing vs SIEM Queries

| Log Parsing                                        | SIEM Queries                                            |
| -------------------------------------------------- | ------------------------------------------------------- |
| Extracts meaningful information from raw logs.     | Searches and analyzes collected log data.               |
| Converts unstructured data into structured fields. | Uses structured fields to investigate security events.  |
| Uses Regex, JSON, CSV, and key-value parsing.      | Uses SPL, KQL, AQL, and other query languages.          |
| Focuses on extracting information.                 | Focuses on searching, analyzing, and detecting threats. |

## Remember

- **SIEM:** Collects and analyzes security logs from different sources.
- **SIEM Queries:** Search and analyze security events.
- **SPL:** Search Processing Language used by Splunk.
- **KQL:** Kusto Query Language used by Microsoft Sentinel.
- **AQL:** Ariel Query Language used by IBM QRadar.
- **Event Correlation:** Connects related events to identify suspicious activities.

**SOC Analyst Tip:** Learning SIEM query languages is important for SOC analysts because they need to investigate thousands or millions of log events efficiently. Start with filtering, grouping, counting, and time-based searches before moving to advanced threat-hunting queries.
