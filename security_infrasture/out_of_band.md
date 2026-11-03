## Out-of-Band Configuration in WAF

- Out-of-band deployment means positioning a WAF outside
  the direct network traffic path.
- The WAF receives copies of network traffic instead of
  processing the original traffic.
- The original traffic continues to the web server.
- The WAF analyzes copied HTTP/HTTPS traffic to identify
  suspicious activities.
- It can generate alerts when malicious requests are detected.
- It normally cannot directly block the original requests.

### How It Works

1. A client sends an HTTP/HTTPS request.
2. The original request is forwarded to the web server.
3. A network device creates a copy of the traffic.
4. The copied traffic is sent to the out-of-band WAF.
5. The WAF inspects the copied traffic.
6. If suspicious activity is detected, it generates an alert.
7. The security administrator investigates and takes action.

### Advantages

- Minimal latency impact on original traffic.
- Does not sit directly in the traffic path.
- Useful for monitoring and threat detection.
- Does not directly interrupt normal traffic.

### Disadvantages

- Cannot normally block original malicious requests.
- Primarily provides detection rather than prevention.
- Requires additional enforcement mechanisms.

### Inline vs Out-of-Band

Inline:

- Original traffic passes through the WAF.
- Can inspect and block malicious requests.
- Provides real-time prevention.

Out-of-Band:

- Receives copies of original traffic.
- Inspects traffic and generates alerts.
- Normally cannot directly block original requests.
