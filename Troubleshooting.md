# Troubleshooting

| Problem | What to try |
| --- | --- |
| **Connect fails** | Check the portal URL form (see [[Connecting-to-a-portal]]), that the MAC matches the panel exactly, and that the device is active with a package. Try `/server/load.php` or `/portal.php` instead of `/c/`. |
| **Channel list loads but video is black** | Turn **Use built-in VLC playback** off (or on) to switch engine. Start with an HLS or MPEG-TS stream using H.264 video and AAC audio, especially on older Fire TV Sticks. |
| **No guide or replay** | Depends on your portal and package. Channels without **↶** have no catch-up. |
| **"App not installed" when updating** | The installed copy was signed with a different key. Uninstall and reinstall (see [[Installing]]). |
| **"Could not check for updates"** | Check the feed address in **Software updates** and the internet connection. |
| **Portal asks for extra login** | Portals that need provider-specific login or device binding may need an integration. Open an issue. |

Reporting a bug: open an issue on GitHub with device model, Android/Fire OS version, Harbor TV version and portal type.
