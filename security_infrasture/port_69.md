## Port 69 (UDP) – TFTP

**Definition:**
TFTP (Trivial File Transfer Protocol) is a lightweight
file transfer protocol used to transfer files between
devices over a network.

**Port and Protocol:**

- Port: 69
- Transport Protocol: UDP

**Common Uses:**

- Configuration Backup: Stores router and switch configurations.
- Network Booting: Transfers boot files during device startup.
- Firmware Transfer: Transfers firmware images to network devices.
- File Transfer: Transfers small files between devices.

**TFTP vs. FTP:**

| TFTP                        | FTP                                 |
| --------------------------- | ----------------------------------- |
| Uses UDP port 69.           | Uses TCP ports 20 and 21.           |
| Lightweight and simple.     | More feature-rich.                  |
| No built-in authentication. | Supports user authentication.       |
| No built-in encryption.     | Standard FTP does not encrypt data. |

**Cybersecurity Risks:**

- No built-in authentication.
- No built-in encryption.
- Unauthorized access.
- Information disclosure.

**Security Recommendations:**

- Restrict access to trusted networks.
- Disable TFTP when it is not needed.
- Use secure file transfer alternatives when possible.
