# SPL vs KQL (SIEM Query Languages)

**SPL (Search Processing Language)** and **KQL (Kusto Query Language)** are query languages used by SOC analysts to search, filter, analyze, and investigate security events.

The main difference is the SIEM platform where they are commonly used:

- **SPL:** Used by Splunk.
- **KQL:** Used by Microsoft Sentinel and other Microsoft data-analysis services.

Both languages help SOC analysts investigate failed logins, suspicious IP addresses, malware alerts, brute-force attacks, and other security incidents.

## 1. SPL vs KQL Comparison

| Feature          | SPL                                  | KQL                                             |
| ---------------- | ------------------------------------ | ----------------------------------------------- |
| Full name        | Search Processing Language           | Kusto Query Language                            |
| Common SIEM      | Splunk                               | Microsoft Sentinel                              |
| Syntax style     | Commands connected with pipes (`\|`) | Table-based queries connected with pipes (`\|`) |
| Starting point   | Usually an index                     | Usually a table                                 |
| Filtering        | `search`, `where`                    | `where`                                         |
| Counting         | `stats count`                        | `summarize count()`                             |
| Sorting          | `sort`                               | `sort by`                                       |
| Selecting fields | `table`                              | `project`                                       |
| Time filtering   | `earliest`, `latest`                 | `where TimeGenerated`                           |
| Main purpose     | Search and analyze machine data      | Query and analyze structured data               |

## 2. Same Query Written in SPL and KQL

Let's imagine a SOC analyst wants to find failed login attempts.

### Example 1: Find failed login attempts

**SPL (Splunk)**

```spl
index=security
status=failed
```

**KQL (Microsoft Sentinel)**

```kusto
SecurityEvent
| where EventID == 4625
```

- SPL searches the `security` index for events where `status=failed`.
- KQL searches the `SecurityEvent` table for Windows failed logon events (Event ID 4625).

### Example 2: Count failed login attempts by user

**SPL**

```spl
index=security
status=failed
| stats count by user
```

**KQL**

```kusto
SecurityEvent
| where EventID == 4625
| summarize count()
    by Account
```

Both queries count failed login events and group the results by user account.

### Example 3: Search for a specific IP address

**SPL**

```spl
index=security
src_ip="192.168.1.10"
```

**KQL**

```kusto
SecurityEvent
| where IpAddress
    == "192.168.1.10"
```

Both queries search for events associated with the specified IP address, assuming the data contains that field.

### Example 4: Find events from the last 24 hours

**SPL**

```spl
index=security
earliest=-24h
```

**KQL**

```kusto
SecurityEvent
| where TimeGenerated
    >= ago(24h)
```

Both queries retrieve events from the last 24 hours.

## 3. Important Commands to Learn

| SPL command | KQL equivalent           | Purpose                  |
| ----------- | ------------------------ | ------------------------ |
| `search`    | `where`                  | Search/filter events     |
| `where`     | `where`                  | Filter using conditions  |
| `stats`     | `summarize`              | Calculate statistics     |
| `table`     | `project`                | Select fields            |
| `sort`      | `sort by`                | Sort results             |
| `dedup`     | `distinct`               | Find unique values       |
| `eval`      | `extend`                 | Create calculated fields |
| `timechart` | `summarize` with `bin()` | Analyze events over time |

## 4. Which One Should You Learn First?

### SPL — Splunk

Learn SPL if you want to work with organizations using Splunk for log analysis and security monitoring.

### KQL — Microsoft Sentinel

Learn KQL if you want to work with Microsoft's security ecosystem, including Sentinel and Defender XDR.

**My recommendation:** Learn the fundamentals of both. Start with SPL if you're practicing in Splunk, then learn KQL. Once you understand filtering, grouping, counting, and time-based queries in one language, learning the other becomes easier.

## 5. Recommended Learning Order for a SOC Analyst

1. Understand logs and log fields.
2. Learn basic SPL or KQL syntax.
3. Practice filtering events using `where`.
4. Learn counting and grouping using `stats` or `summarize`.
5. Practice investigating failed logins and brute-force activity.
6. Learn event correlation and threat hunting.

**Important:** SPL and KQL are query languages, not SIEM platforms. Splunk and Microsoft Sentinel are platforms that use these languages to investigate security data.
