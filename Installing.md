# Installing Harbor TV

Download link: **https://joelkobjoll.github.io/harbortv/HarborTV.apk**

## Fire TV Stick (Downloader app)

1. On the Fire TV home screen, search for **Downloader** and install it.
2. Go to **Settings > My Fire TV > Developer options > Install unknown apps** and turn it on for **Downloader**. (If *Developer options* is hidden: **Settings > My Fire TV > About**, click the device name 7 times.)
3. Open Downloader, type `https://joelkobjoll.github.io/harbortv/HarborTV.apk` and press **Go**.
4. Select **Install**, then **Done**. Delete the downloaded file when Downloader asks.

## Android TV / Google TV

Same as Fire TV: install **Downloader** from the Play Store, allow it to install unknown apps (**Settings > Apps > Security & restrictions > Unknown sources**), then open the link above.

## Android phone

Open the link in the browser, allow your browser to install apps when prompted, and tap **Install**.

## With ADB (advanced)

Enable **ADB debugging** in Developer options, then from a computer on the same network:

```bash
adb connect FIRE_TV_IP:5555
adb -s FIRE_TV_IP:5555 install -r HarborTV.apk
```

## Coming from version 1.45 or earlier

Older copies were signed with a different key, so Android will refuse to install the new version on top. Uninstall the old Harbor TV first (note your portal URL and MAC), then install as above. This happens only once.
