![QR Code Scanner](./images/scan2.png)

This is where you capture the QR code sequence using the camera preview. 

If you are restoring your [private key](Key-Import) from the backup file, pay attention to the *Remaining Codes* list. In the above example, codes 1 and 3 have not been scanned yet.

## Recent Values
The session is locked after 5 minutes of inactivity - sounds familiar? This is a shortcut to the latest entries you have decrypted with *OneMoreSecret* so you don't have to look them up again. The shortcuts keep the encrypted version, so it only takes a fingerprint scan to get to it. The symbol represents the type of the secret.

## Toolbar Options
- [Password Generator](Password-Generator)
- [Encrypt Text](Encrypt-Text)
- [Bitcoin Address Generator](Crypto-Address-Generator)
- [Settings ➔ PIN Setup and Phone Lock](PIN-Setup)
- [Settings ➔ Private Key Management](Key-Management)


New encrypted output uses bare Base64 with a decoded `%OMS-` v1 marker. Existing `oms00_` ciphertext remains readable and should be kept as-is. See [OMS v1 transition](Protocol-Transition).
