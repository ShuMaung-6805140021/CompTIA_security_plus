Cryptographic Erase

- Cryptographic Erase (CE) is a data sanitization method that makes encrypted data inaccessible by securely destroying or sanitizing the encryption key needed to decrypt it
- Many modern storage devices encrypt data automatically or support hardware-based encryption. Instead of overwriting every stored bit, cryptographic erase targets the key that protects the data.

1. How does Cryptographic Erase work?

- Data is encrypted: The storage device stores data in encrypted form.
- An encryption key protects the data: The correct key is required to decrypt and read the information.
- The key is securely erased: The relevant encryption key is sanitized.
- The encrypted data becomes inaccessible: Without the key, the original information should be infeasible to recover, provided the encryption and key management were implemented correctly.

2. Example

- A company wants to dispose of an SSD containing confidential customer information.
- If the SSD encrypted its data and uses a suitable cryptographic erase implementation, the company can sanitize the relevant encryption key.
- The data remains physically stored in encrypted form, but without the necessary key, it should be infeasible to decrypt.

- Important: Cryptographic Erase is not a universal replacement for every Secure Erase technique. It works only when encryption and key management meet the required security conditions, and the result must be verified. NIST includes it as a sanitization technique in its guidance.
