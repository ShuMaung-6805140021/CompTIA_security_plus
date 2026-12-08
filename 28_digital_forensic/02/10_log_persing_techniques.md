# Log Parsing Techniques

**Log Parsing** is the process of analyzing raw log data and extracting meaningful information and events from large volumes of log records.

In cybersecurity, SOC analysts use log parsing techniques to identify suspicious activities, detect security threats, and investigate incidents more efficiently.

## 1. Why Is Log Parsing Important?

**Examples:**

- **Threat Detection:** Identify suspicious activities from large volumes of logs.
- **Event Identification:** Extract important security events from raw log data.
- **Data Filtering:** Remove unnecessary information and focus on relevant events.
- **Incident Investigation:** Find evidence related to security incidents.
- **Automation:** Help SIEM tools process and analyze logs automatically.

## 2. Common Log Parsing Techniques

### 1. Regular Expressions (Regex)

Regular Expressions are patterns used to search, match, and extract specific information from text-based logs.

**Example:**

```regex
\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}
```

This pattern matches text that looks like an IPv4 address.

### 2. Key-Value Parsing

Extract information using key-value pairs from structured logs.

**Example:**

```plaintext
user=admin src_ip=192.168.1.10 action=login status=failed
```

**Extracted information:**

| Key    | Value        |
| ------ | ------------ |
| user   | admin        |
| src_ip | 192.168.1.10 |
| action | login        |
| status | failed       |

### 3. JSON Parsing

Extract information from logs stored in JSON format.

**Example:**

```json
{
  "timestamp": "2026-12-08T10:30:00",
  "user": "admin",
  "source_ip": "192.168.1.10",
  "event": "failed_login"
}
```

A SIEM can parse these fields and use them for security analysis.

### 4. CSV Parsing

Extract information from logs stored in Comma-Separated Values (CSV) format.

**Example:**

```csv
timestamp,username,source_ip,status
10:30:00,admin,192.168.1.10,failed
10:31:00,john,192.168.1.20,success
```

## 3. Practical Cybersecurity Example

Imagine a company generates thousands of authentication logs every day.

A SOC analyst wants to identify failed login attempts.

**Raw log data:**

```plaintext
10:30:00 user=admin src_ip=192.168.1.10 status=failed
10:31:00 user=john src_ip=192.168.1.20 status=success
10:32:00 user=admin src_ip=192.168.1.10 status=failed
10:33:00 user=admin src_ip=192.168.1.10 status=failed
```

**After parsing and filtering:**

```plaintext
User:          admin
Source IP:     192.168.1.10
Failed Logins: 3
```

The SOC analyst can investigate whether this activity indicates a possible brute-force attack.

## 4. Log Parsing in Splunk

Splunk is a SIEM platform that can extract and analyze information from machine-generated logs.

**Example SPL query:**

```spl
index=security status=failed
| stats count by user, src_ip
```

**Explanation:**

- `index=security` – Search logs stored in the security index.
- `status=failed` – Filter failed login events.
- `stats count by user, src_ip` – Count failed login events grouped by username and source IP.

## 5. Comparison of Log Parsing Techniques

| Technique                   | Main Purpose                              |
| --------------------------- | ----------------------------------------- |
| Regular Expressions (Regex) | Extract specific patterns from text.      |
| Key-Value Parsing           | Extract information from key-value pairs. |
| JSON Parsing                | Extract fields from JSON-formatted logs.  |
| CSV Parsing                 | Extract information from CSV files.       |

## Remember

- **Log Parsing:** Extract meaningful information from raw logs.
- **Regex:** Finds specific patterns in text.
- **Key-Value Parsing:** Extracts information using keys and values.
- **JSON Parsing:** Processes structured JSON logs.
- **CSV Parsing:** Processes comma-separated log data.
- **Splunk:** Uses SPL to search, filter, parse, and analyze log data.

**SOC Analyst Tip:** Log parsing helps SOC analysts turn large amounts of raw log data into structured information that can be searched, correlated, and used to detect security threats.
