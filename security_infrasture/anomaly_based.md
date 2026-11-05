- Anomaly-based IDS is an intrusion detection method that monitors network traffic or system activities and compares them against an established baseline of normal behavior to identify unusual activities that may indicate a security threat.

- Its main purpose is to detect abnormal behavior that deviates from normal patterns, including potentially unknown attacks.

1. How Does Anomaly-Based IDS Work?
1. Establishes a Baseline: Learns or defines what normal network traffic and system behavior look like.
1. Monitors Activities: Continuously monitors network traffic or system activities.
1. Compares Behavior: Compares current activities against the established normal baseline.
1. Identifies Anomalies: Detects unusual activities that significantly deviate from normal behavior.
1. Generates Alerts: Notifies security administrators or SOC analysts about suspicious activities.

1. Example
   Imagine a company normally transfers around 100 MB of data per day.

Suddenly, an employee's computer transfers 20 GB of data to an unfamiliar external IP address.

- IDS monitors the network traffic.
- IDS compares the current traffic against the normal baseline.
- IDS identifies the unusually large data transfer.
- IDS considers this behavior suspicious.
- IDS generates a security alert.

- Anomaly-based IDS can detect unusual behavior even when the exact attack signature is not previously known. However, unusual legitimate activities can also trigger false positives.

## five anomaly-based detection systems are - statistical, protocol, traffic, rule/hueristic, application-based
