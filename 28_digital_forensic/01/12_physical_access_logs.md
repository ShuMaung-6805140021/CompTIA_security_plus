# Physical Access Logs

**Physical Access Logs** track real-world activities and movements of people entering or accessing physical locations, buildings, rooms, and restricted areas.

They help investigators understand **who entered a physical location, when they entered, and which access method they used.**

## Examples of Physical Access Logs

| System                  | Example of Activity                     | What the Log Records                                                 |
| ----------------------- | --------------------------------------- | -------------------------------------------------------------------- |
| **Data Center Door**    | Swiping an access badge at the entrance | Who entered the data center and when                                 |
| **Server Cage Reader**  | Scanning a fingerprint                  | Whose fingerprint was verified and when access was granted or denied |
| **Parking Garage Gate** | Swiping a vehicle access card           | Which vehicle or employee entered or exited the parking garage       |

## Practical Examples

### 1. Data Center Door

An employee uses an access badge to enter a data center:

```plaintext
User: John
Location: Data Center Entrance
Action: Badge Swipe
Result: Access Granted
Time: 09:00 AM
```

### 2. Server Cage Reader

An employee uses a fingerprint to access a restricted server cage:

```plaintext
User: Sarah
Location: Server Cage A
Action: Fingerprint Scan
Result: Access Granted
Time: 09:30 AM
```

### 3. Corporate Parking Garage

An employee swipes a vehicle access card at the parking gate:

```plaintext
User: David
Location: Corporate Parking Garage
Vehicle: ABC-1234
Action: Vehicle Gate Swipe
Result: Access Granted
Time: 08:45 AM
```

## Why Are Physical Access Logs Important?

1. **Prevent unauthorized physical access:** Identify people attempting to enter restricted areas.
2. **Investigate security incidents:** Determine who entered a building or sensitive area and when.
3. **Protect critical infrastructure:** Monitor access to data centers, server rooms, and equipment.
4. **Support investigations:** Compare physical entry records with digital activity logs to build a timeline of events.

## Remember for Exams

| Term                     | Meaning                                                        |
| ------------------------ | -------------------------------------------------------------- |
| **Physical Access Logs** | Track real-world access to buildings and restricted areas      |
| **Badge Swipe**          | Using an access card to enter a building or room               |
| **Fingerprint Reader**   | Using a fingerprint to verify identity                         |
| **Vehicle Gate Swipe**   | Using an access card or credential to enter a parking facility |

**Easy way to remember:** Physical Access Logs answer:

- **WHO** entered the location?
- **WHERE** did they enter?
- **WHEN** did they enter?
- **HOW** did they gain access?

**Important distinction:** Logical Access Logs track access to digital resources, while Physical Access Logs track access to real-world locations.
