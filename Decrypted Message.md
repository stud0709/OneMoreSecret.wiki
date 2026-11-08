![Decrypted Message](./images/decrypted_message.png)

The decrypted message is displayed on this screen. The text is hidden per default, you can make it visible with the *eye* symbol (top right of the screen) if needed. 

You can use [auto-type](Auto-Type) and other tools without making the text visible. The comment below the *TYPE* button shows, what piece of information is currently available.

## Other Decrypted Message Plugins: 
- [Crypto Currency Address](Crypto-Address)

## Update an older format

After decrypting legacy ciphertext, choose **Update format**. For messages/passwords, OTPs and Bitcoin keys, use **Type** to send the updated ciphertext to your computer over Bluetooth, or use Copy or Share. OTP conversion retains the seed, and crypto-address conversion retains the private-key bytes. For files, the action shares a new `.oms` file for the same RSA recipient. Original ciphertext is retained; current v1 secrets need no update. Old Nostr pairings must be recreated.

For a Bitcoin key, choose **Create backup** in the updated-message screen to save or print a new cold-wallet HTML document. It includes the unchanged public address and its QR code, and the updated encrypted private key as QR codes and Base64 text. Save it from the share sheet; updating the format does not create a new wallet.
