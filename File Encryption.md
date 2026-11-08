## What it is for
At times, you will want to store some sensitive information in the cloud. If you don't want Google to snoop around in your files, it is a good idea to encrypt them. It will also protect your data if it is accidentally exposed to a third party.

## How it Works
You can encrypt single files on your smartphone using *Send To* aka *Share* functionality of your device as follows:
- Locate the file on your smartphone.
- Select *OneMoreSecret* from the *Send To* menu.
- *OneMoreSecret* will open the File Encryption screen as shown below. Select the key you want to use.
- Your file will be encrypted, the result has the same file name with *.oms* at the end.
- The *Send To* dialog will open again, this time for the resulting file.

![File Encryption](./images/encrypt_file.png)

## Decryption
If you want to decrypt an *.oms* or legacy *.oms00* file, just send it to *OneMoreSecret* again. It will ask for your fingerprint to access the required key, decrypt the data and bring up the *Send To* dialog for the resulting file.

You can also decrypt files that are stored on your PC. This feature is available in [omsCompanion](https://github.com/stud0709/oms_companion#decrypting-files).

## Some technical details
The encryption works exactly the same way the password encryption does. For every file, a unique AES key is generated, which is then encrypted by the RSA key you select in the dialog. The key is stored together with the encrypted data, so every file has all you need to decrypt it again - well, provided you have the right key in your phone.

New files use authenticated chunk records. Decryption stages plaintext privately and shares the result only after all records and the completion marker validate. Failure or cancellation removes the staging file and preserves an existing destination. See [OMS v1 transition](Protocol-Transition).

## Update an older format

After decrypting legacy ciphertext, choose **Update format**. For messages/passwords, OTPs and Bitcoin keys, use **Type** to send the updated ciphertext to your computer over Bluetooth, or use Copy or Share. OTP conversion retains the seed, and crypto-address conversion retains the private-key bytes. For files, the action shares a new `.oms` file for the same RSA recipient. Original ciphertext is retained; current v1 secrets need no update. Old Nostr pairings must be recreated.
