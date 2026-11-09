# Device Spoofing – CompTIA Security+

## Definition

Device Spoofing occurs when an attacker impersonates a legitimate device to trick users or other systems into believing that the attacker's device is trusted.

**In simple words:**
Device Spoofing = Pretending to be a legitimate device to trick someone into connecting to or communicating with an attacker's device.

**Main Goal:** Gain unauthorized access, intercept communications, or steal sensitive information.

## Examples

1. Bluetooth Device Spoofing
   - An attacker creates a device with a name similar to legitimate Bluetooth headphones.
   - The fake device appears in the Bluetooth device list.
   - A user mistakenly connects to the attacker's device.
   - The attacker may exploit the connection or access exposed services.

2. Wi-Fi Device Spoofing
   - An attacker creates a fake access point with a name similar to a legitimate network.
   - A user mistakenly connects to the attacker's access point.
   - The attacker may intercept or manipulate network traffic.
   - Commonly associated with an Evil Twin Attack.

3. MAC Address Spoofing
   - An attacker changes their device's MAC address to impersonate another device.
   - The attacker may bypass basic MAC-based access restrictions.
   - MAC filtering alone is not strong authentication.

## Security Risks

1. Unauthorized Access – Attackers impersonate trusted devices to bypass weak access controls.
2. Data Theft – Attackers may steal sensitive information.
3. Man-in-the-Middle (MITM) – Attackers may intercept communications between devices.
4. Network Intrusion – Attackers may connect to networks by impersonating authorized devices.
5. Credential Theft – Fake devices or access points may trick users into entering credentials.

## Example: Device Spoofing Attack

1. The legitimate company Wi-Fi is named Company_WiFi.
2. An attacker creates a fake Wi-Fi access point with the same name.
3. An employee sees the familiar network name.
4. The employee connects to the attacker's fake access point.
5. The attacker may monitor or manipulate the employee's network traffic.

## Security Best Practices

- Verify legitimate network access points.
- Use WPA2/WPA3 security.
- Implement certificate-based authentication where appropriate.
- Avoid connecting to suspicious devices or networks.
- Use strong network authentication.
- Do not rely on MAC address filtering as the only access control.
- Monitor networks for unauthorized devices.

## Device Spoofing vs. Insecure Device Pairing

- Device Spoofing: An attacker impersonates a legitimate device.
- Insecure Device Pairing: Devices connect without proper authentication or security controls.

## Key Point

Device Spoofing = Impersonating a legitimate device to trick users or systems into trusting an attacker's device.
