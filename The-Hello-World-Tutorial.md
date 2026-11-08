⚠️ **WARNING**: The images in this tutorial may potentially trigger seizures for people with photosensitive epilepsy. Viewer discretion is advised.

The QR images and sample HTML in this tutorial are **legacy v0 compatibility examples** and remain readable. For the new format, see the [v1 Hello World example](Protocol-v1-Example). Never use a published tutorial key for real secrets.

In this tutorial you will get familiar with the core functionality of the oneMoreSecret app. 

## Step 1. Setup biometrics
Please make sure that you have turned on biometrics in your Android device. Go to your phone settings, search for *fingerprint* and set your biometric preferences to fingerprint. 

## Step 2. Install OneMoreSecret app
<a href='https://play.google.com/store/apps/details?id=com.onemoresecret&gl=DE&pcampaignid=pcampaignidMKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1'><img width="200" alt='Get it on Google Play' src='https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png'/></a> <a href="https://apt.izzysoft.de/fdroid/index/apk/com.onemoresecret/"><img src="https://gitlab.com/IzzyOnDroid/repo/-/raw/master/assets/IzzyOnDroid.png" width="200" alt="Get it on IzzyOnDroid"></img></a>

For desktop version, continue with [Step 3](#setp-3-import-private-key). For mobile version, continue with [Step 5](#step-5-mobile-phone-integration).

## Setp 3. Import Private Key
You will generate your own Private Key in omsCompanion. We have prepared a sample key for this tutorial. To import it, please open the app and scan the following QR code sequence: 

![Sample Key](images/hello_world_key.gif)

The transport password for the key is `we are all mad here`

[*DECRYPT* and *SAVE* the key](Key-Import) - it will be stored in your phone's key store.

## Step 4. Decrypt the secret message
Now it is time to decrypt a secret message. 

Here it is:

![Sample message](images/hello_world_test.gif)

- The app will ask for your fingerprint and decrypt the message. 
- You can reveal the message with the switch on top of the screen.
- In case you want to type the message to your PC, please refer to the [Auto-Type](Auto-Type) section.

## Step 5. Mobile Phone Integration.

The mobile integration works in two ways. The first one is a specific link integrated into the HTML page - this method is widely used in [oms4web](https://github.com/stud0709/oms4web). 

Due to restrictions of GitHub Pages, we have prepared a separate [test page](https://stud0709.github.io/oms_intent_test/) with the `hello_world` key and a test message. 

The other way is plain text: 

`oms00_AAEAAAAg21N0EVMYnl7uMSeQGZwFfGf43ysMvANVTWWN7OJ/pzkAAAAQ87NChX7bQv1P35zZlTBICAEABmwOQYvROKWcWUI32CtAttm9m7EmghJRERlcnjOc8PhArnkGtGYq9M2sS0ZSNnsZuH7w6hD/LcAEUnWRQ34ynGy/jsiv4B4iwA3y0i6cFBmrh2jJEpZxL3gNPRGNfcep6eey22RUNE+CJflf91ttUTJKW3FyKTB9Yed7hqSy5xeYbFuL1h6mWLo3ZHtth+A0HGZXG0V18uwdr/fv7QkmXLT65KOzlv8a5+vjnTKF/S8u9IjC8/D9XixbScB9NuaCFK2Qq0eJ1Hu9bVEFYaGhdgWqhRB/9y6g776ghRkRzXlu8Z/oExVZ9aN5DUg4awGzs0YamMBKP6fkYFXHuyBE6QAgYc2BkuxKjYyNM9EHcai+tE27uS3qKRYoRW1/xpbOPdg=`

Just select this text on your phone and share it with OneMoreSecret (alternatively, you can use the clipboard of your smartphone).

Congratulations, you have successfully decrypted your first message! 🎉

## Setp 6. Generate and Encrypt a New Password
Now it's time to generate a new password.

Go back to the [QR scanner](QR-Code-Scanner) screen and choose [Password Generator](Password-Generator) from the menu. 

![password generator](./images/password_generator.png)

You can activate or disable different character classes, adjust length, generate other suggestions with 🪄 or edit the password manually. Once done, press and hold the key entry under *Encrypt With* - this will put your password into an encryption envelope. 

Whether encrypted or not, you can copy it to the clipboard, send it to another Android app or type via Bluetooth.

## Step 7. Cleanup

⚠️ Feel free to play around with the test key, just remember not to use it for your real passwords. 

If you now want to delete the test key or create your own, please follow from the [QR scanner](QR-Code-Scanner) screen to [Private Keys](Key-Management).

