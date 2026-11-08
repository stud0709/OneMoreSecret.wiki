# OneMoreSecret Privacy Policy

Last updated: **8 November 2026**

OneMoreSecret is developed by Yuriy Dzhenyeyev (GitHub: **stud0709**). For privacy questions or deletion requests, contact [stud0709.github@gmail.com](mailto:stud0709.github@gmail.com).

## Secrets and local storage

OneMoreSecret does not require an account or upload your secrets to a developer-operated server. Passwords, OTP secrets, private keys and files are processed on your device. Stored private keys are protected using Android Keystore, and app preferences are encrypted locally.

Camera access is used to recognize QR codes on the device. Scanning does not upload camera images. Android handles biometric authentication; OneMoreSecret does not receive fingerprint images or biometric templates.

You control exports, sharing and auto-type. These actions can send encrypted backups or decrypted information to another app or computer, depending on the action you choose. The receiving app, computer or storage service handles its copy under its own practices. Decrypted exports and diagnostic files can remain in the app's temporary storage until cleanup.

## Optional Nostr connections

If you enable Nostr pairing, the app connects to the relay servers configured for that pairing. Secret and key-exchange message contents are encrypted between the paired endpoints. Relays can observe connection information, including your IP address, timing, message sizes, Nostr public keys and topics. Relay operators control their own logging and retention.

Clearing the pairing stops that connection and removes the locally stored pairing credentials. It does not delete copies or logs already held by relays. Local encryption, decryption and QR scanning work without Nostr.

## Google Play and FOSS editions

The standard edition distributed through Google Play uses Google's ML Kit barcode scanner. Recognition happens on the device. The SDK also collects device and app information, per-installation identifiers, performance metrics, API configuration, input/output sizes, feature versions, event types and error codes for diagnostics and usage analytics. Google transmits this SDK data over HTTPS. See [Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure) and [Google's privacy policy](https://policies.google.com/privacy).

The FOSS edition does not include Google ML Kit and uses a different local QR scanner.

## Support and diagnostic reports

Support and crash reports are not sent automatically. If you choose to email a report, your email app sends it to the developer. Reports include app, device and Android version information, error details when available, and logcat output if you include it. The developer also receives your email address, message and any attachments you send. Review reports before sending them because logs or attachments may contain sensitive information. Your email provider processes the email under its own privacy policy.

Support correspondence is retained for as long as needed to investigate and resolve your request and meet applicable legal obligations. Contact the address above to request deletion.

## Retention and deletion

App data stays on your device until you delete it, clear the app's storage or uninstall the app. You can delete individual keys in Key Management and clear a Nostr pairing using its **Clear** action. Temporary exports and diagnostic files may remain until cleanup. Deleting local data does not remove exported backups or copies held by recipients, storage providers or relays; manage those copies separately.

## Changes to this policy

Updates are published on this page with a revised date.

### Version history

- 8 November 2026: Clarified local processing, optional Nostr connections, edition-specific SDK data collection, support reports, retention and deletion.
- 14 March 2023: Initial version.
