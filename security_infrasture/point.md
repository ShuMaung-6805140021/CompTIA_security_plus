# Starting Point and Ending Point in Firewall

## 1. Definition

- **Starting Point:** The first IP address or port number in a specified range.
- **Ending Point:** The last IP address or port number in a specified range.

A firewall uses these values to determine which IP addresses or ports a firewall rule applies to.

## 2. IP Address Range Example

Example configuration:

| Firewall Setting    | Value        |
| ------------------- | ------------ |
| Action              | DENY         |
| Starting IP Address | 192.168.1.10 |
| Ending IP Address   | 192.168.1.50 |

**Explanation:**

- The firewall rule applies to IP addresses from `192.168.1.10` to `192.168.1.50`.
- If the action is DENY, matching traffic involving these IP addresses will be blocked.

## 3. Port Range Example

Example configuration:

| Firewall Setting | Value |
| ---------------- | ----- |
| Action           | DENY  |
| Starting Port    | 20    |
| Ending Port      | 25    |

**Explanation:**

The firewall rule applies to ports 20 through 25, inclusive.

| Port | Service     |
| ---- | ----------- |
| 20   | FTP Data    |
| 21   | FTP Control |
| 22   | SSH         |
| 23   | Telnet      |
| 24   | Unassigned  |
| 25   | SMTP        |

If the action is DENY, matching traffic using these destination ports will be blocked.

## 4. Types of Ranges in Firewall Rules

| Type                   | Meaning                                                |
| ---------------------- | ------------------------------------------------------ |
| Source IP Range        | Range of IP addresses from which traffic originates.   |
| Destination IP Range   | Range of IP addresses that traffic is trying to reach. |
| Source Port Range      | Range of ports used by the sending application.        |
| Destination Port Range | Range of ports used by the receiving service.          |

## 5. Important Notes

- Starting Point represents the beginning of a range.
- Ending Point represents the end of a range.
- The firewall rule applies to the values between these two points, including both endpoints.
- These settings can be used for both IP address ranges and port ranges.
- Whether traffic is allowed or blocked depends on the firewall rule's action (ALLOW or DENY).

**Remember:**

- Starting Point = Beginning of the range.
- Ending Point = End of the range.
