# Updates

Harbor TV checks for a new version every time it starts. When one is available it asks **Download** / **Later**. After downloading, it verifies the file and opens the Android installer: select **Install** (or **Update**).

The update address is set in **Portal settings > Software updates**. New installs already use:

```
https://joelkobjoll.github.io/harbortv/update.json
```

Leave the field empty to turn update checks off.

## Why an update can be refused

Harbor TV only installs an update that:

- matches the checksum published with it,
- is a newer version of Harbor TV,
- is signed with the same key as the installed app.

If you installed version 1.45 or earlier, see [[Installing]] for the one-time reinstall.

The first time, Android may ask you to allow **Harbor TV** to install unknown apps. Allow it.
