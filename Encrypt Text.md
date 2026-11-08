Here you can encrypt an arbitrary text. 

![encrypt text](./images/encrypt_text.png)

This screen will also pop up if you *share* a piece of text with OneMoreSecret from another app.

Please refer to the [Password Generator](Password-Generator) help file for  detailed description, this screen reuses its functionality.

New encrypted output uses bare Base64 with a decoded `%OMS-` v1 marker. Existing `oms00_` ciphertext remains readable and should be kept as-is. See [OMS v1 transition](Protocol-Transition).
