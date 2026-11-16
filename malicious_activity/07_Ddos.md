# Distributed Denial of Service (DDoS)

A **Distributed Denial of Service (DDoS)** is an attack in which multiple machines simultaneously send massive amounts of traffic or requests to a single target server or network to overwhelm its resources and make services unavailable to legitimate users.

Unlike a traditional DoS attack, which typically originates from a single source, a DDoS attack uses multiple sources.

## 1. How does a DDoS attack work?

1. An attacker compromises multiple computers or devices.
2. The compromised devices become part of a **botnet**.
3. The attacker remotely controls these devices.
4. All compromised devices simultaneously send massive amounts of traffic to the target server.
5. The server becomes overwhelmed.
6. Legitimate users cannot access the service.

## 2. What is a Botnet?

A **Botnet** is a network of compromised computers or devices that an attacker remotely controls to perform malicious activities.

- **Bot:** An individual compromised device.
- **Botnet:** A collection of compromised devices.
- **Botmaster:** The attacker who controls the botnet.

## 3. DoS vs DDoS

| Term           | DoS                              | DDoS                                           |
| -------------- | -------------------------------- | ---------------------------------------------- |
| Full Name      | Denial of Service                | Distributed Denial of Service                  |
| Attack Sources | Usually one source               | Multiple sources                               |
| Traffic        | Excessive traffic                | Excessive distributed traffic                  |
| Detection      | Source may be easier to identify | Identifying all sources is more difficult      |
| Example        | One computer floods a server     | Hundreds of compromised devices flood a server |

## 4. Common Types of DDoS Attacks

| Attack            | Explanation                                                       |
| ----------------- | ----------------------------------------------------------------- |
| SYN Flood         | Sends excessive TCP SYN packets without completing the handshake. |
| UDP Flood         | Sends excessive UDP packets to overwhelm the target.              |
| ICMP Flood        | Sends excessive ICMP Echo Request packets.                        |
| HTTP Flood        | Sends massive HTTP requests to overwhelm a web server.            |
| DNS Amplification | Uses DNS servers to amplify traffic directed at a victim.         |

## 5. Important Terminology

| Term                     | Meaning                                                                                 |
| ------------------------ | --------------------------------------------------------------------------------------- |
| Bot                      | An individual compromised device controlled by an attacker.                             |
| Botnet                   | A network of compromised devices controlled by an attacker.                             |
| Botmaster                | The attacker who controls the botnet.                                                   |
| C2 (Command and Control) | Infrastructure used by an attacker to communicate with and control compromised devices. |
| Zombie                   | A compromised device that is controlled remotely by an attacker.                        |
| Amplification            | A technique that generates a larger amount of traffic using a smaller request.          |
