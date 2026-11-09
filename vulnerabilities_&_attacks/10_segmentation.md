# Network Segmentation – CompTIA Security+

## Definition

Network Segmentation refers to dividing a computer network into smaller, separate sections (segments) to improve security, control network traffic, and prevent unauthorized access between different parts of the network.

**In simple words:**
Segmentation = Dividing a large network into smaller networks to improve security and control communication between them.

**Main Goal:** Limit the spread of attacks, restrict unauthorized access, and reduce the potential damage caused by security breaches.

## Examples

1. Department-Based Segmentation
   - Separate HR, Finance, and IT departments into different network segments.
   - Restrict employees from accessing other departments' resources without authorization.

2. Guest Network Segmentation
   - Separate the internal company network from the guest Wi-Fi network.
   - Allow visitors to access the internet.
   - Prevent visitors from directly accessing internal company resources.

3. VLAN Segmentation
   - Use VLANs (Virtual Local Area Networks) to logically divide a physical network into separate broadcast domains.
   - Example:
     - VLAN 10: HR – 192.168.10.0/24
     - VLAN 20: Finance – 192.168.20.0/24
     - VLAN 30: IT – 192.168.30.0/24
   - Communication between VLANs requires Layer 3 routing and can be controlled using firewall rules or ACLs.

## Benefits of Network Segmentation

1. Attack Containment – Helps prevent attacks from spreading across the entire network.
2. Access Control – Restricts access to sensitive resources.
3. Reduced Attack Surface – Limits the systems and services accessible from each segment.
4. Improved Monitoring – Makes it easier to monitor traffic between network segments.
5. Data Protection – Separates sensitive systems from less trusted networks.

## Example: Ransomware Attack in a Segmented Network

1. A company has three network segments: HR, Finance, and IT.
2. An employee's computer in the HR department becomes infected with ransomware.
3. The attacker attempts to access the Finance network.
4. Firewall rules restrict unauthorized communication between HR and Finance.
5. The ransomware cannot directly access Finance resources through the blocked network paths.
6. The security team isolates the infected HR computer and investigates the incident.

## Common Network Segmentation Technologies

1. VLAN – Logically divides a physical network into separate broadcast domains.
2. Subnetting – Divides an IP network into smaller IP networks.
3. Firewall – Controls traffic between network segments.
4. ACL (Access Control List) – Defines which traffic is permitted or denied.
5. DMZ (Demilitarized Zone) – Creates a separate network zone for public-facing services.
6. Microsegmentation – Creates fine-grained security boundaries around individual workloads or applications.

## Network Segmentation vs. Isolation

- Network Segmentation: Divides a network into smaller sections.
- Isolation: Separates a system or resource from others.

**Important:** Segmentation allows controlled communication between network segments, while isolation may completely block communication.

## Key Point

Network Segmentation = Dividing a network into smaller sections to control communication, restrict unauthorized access, and limit the spread of cyberattacks.
