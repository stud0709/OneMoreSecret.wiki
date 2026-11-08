![new private key](./images/new_private_key.png)

This is a private key generator. Normally, you will use this function only once during the setup (or you will not use it at all if you have restored your private key from the backup document or generated it using [omsCompanion](https://github.com/stud0709/oms_companion)).

Fill in the *key alias* and the *transport password*, click *CREATE*. OneMoreSecret will generate a backup document for you. Please make sure you have saved it before checking the box and activating the key. It will not be stored on the phone until you click *ACTIVATE*.

New backup documents contain a v1 password envelope with AES-256-GCM and a 32-bit PBKDF2 iteration count. Its alias and RSA key pair are encrypted together. Keep the backup and transport password so that you can recover the key. Existing keys need no replacement. See [OMS v1 transition](Protocol-Transition).
