![Key Import](./images/key_import.png)

To import a Private Key, enter its transport password, click *DECRYPT* and then *SAVE*. 

## Key Alias
If you already have a private key with the same alias, a warning will be displayed. You cannot have multiple keys with the same alias - the older entry will be overwritten. 

You can however change the *key alias* if you want to retain the other key as well. 

You encrypted data does not refer to the key alias, it refers to the *fingerprint* of the key, which is unique. So feel free to rename keys if needed.

Both legacy and v1 backups are accepted. The alias of a v1 backup appears after decryption. Both RSA keys are parsed and checked as a pair before saving; preparation failure preserves the existing key. Default legacy iteration overflow is recovered automatically, while unknown custom counts are not guessed. See [OMS v1 transition](Protocol-Transition).

## Update the backup format

After a successful **DECRYPT**, choose **Update format** to create a new private-key backup document in the latest supported OMS format. The Android share sheet lets you save the HTML document; it contains printable QR codes and the encrypted Base64 message.

The new backup contains the same RSA key pair, the alias currently shown in the dialog and the same transport passphrase. It uses fresh encryption parameters and the current PBKDF2 iteration setting, preserving the full count without the legacy overflow. This works for legacy backups (including recovered default-overflow backups) and current backups.

You can create the document before pressing **SAVE**: updating a backup does not import or replace a stored key. Keep your original backup until you have saved and verified the new document.
