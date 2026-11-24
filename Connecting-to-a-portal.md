# Connecting to your portal

## In your IPTV panel

1. Enable the **Stalker / MAG portal**.
2. Add an active device and give it a **MAC address** your panel accepts (for example `00:1A:79:xx:xx:xx`).
3. Assign a **package** with at least one live channel.

## In Harbor TV

1. Open Harbor TV. The setup screen appears on first launch.
2. **Portal URL**: the address from your panel. Any of these forms work:
   - `https://tv.example.com/stalker_portal/c/`
   - `https://tv.example.com/stalker_portal/server/load.php`
   - `https://tv.example.com/portal.php`
3. **MAC**: the same MAC you registered in the panel. This only identifies you to the portal; it does not change the device's network settings.
4. **Serial**: only if your panel requires one.
5. Select **Connect**.

Use HTTPS when the portal supports it. HTTP works for older portals.

You can save several portals and switch between them from the setup screen.
