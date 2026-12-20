# ![PixLite Mk3 for Chataigne](https://raw.githubusercontent.com/advatekcommunitylabs/PixLite-Mk3-Chataigne-Module/8a926309e3183576ff61dd60d53d632f44992370/docs/pixlite-chataigne.svg)

Use a button or timeline cue in [Chataigne](https://benjamin.kuperberg.fr/chataigne/en) to play a SHOWTime scene or playlist stored on your Advatek PixLite® Mk3. Playback status tells you which file is running.

**[Install](#install-the-module)** · [Try a cue](#try-a-cue) · [Troubleshooting](#troubleshooting) · [Discuss](https://discord.com/channels/697400442027769998/1565677428406358088)

## Install the module

You’ll need a **PixLite A4-S Mk3** or **PixLite E16-S Mk3** with operator access enabled. The module uses Chataigne’s built-in WebSocket Client. Version 1.0.0 was tested on Windows with Chataigne 1.10.5 and the PixLite v1.9 API.

**Before you start**, connect the computer and controller to a trusted LAN. If your controller requires an operator password, set the `PIXLITE_OPERATOR_PASSWORD` environment variable on your computer before opening Chataigne. Restart Chataigne if it’s already running.

1. In Chataigne’s module menu, choose **Get more modules...** and install **PixLite Mk3**.
2. Add **Hardware → PixLite Mk3** to your project. Use one instance per controller.
3. Enter the controller’s IPv4 address in **Device address** without a protocol or port. **Operator password variable** takes the variable’s name. Never enter your password there.
4. Run **Verify connection**. Wait for **Ready** and check **Available media** for your scenes and playlists.

<details>
<summary>Manual installation and network setup</summary>

[Download the module ZIP](https://github.com/advatekcommunitylabs/PixLite-Mk3-Chataigne-Module/archive/refs/heads/main.zip). Copy `module.json` and `moduleScript.js` together into a folder named `PixLiteMk3` under `Documents/Chataigne/modules/`. Reload the modules, then continue from step 2. Keep only one installed copy.

Use a trusted local network. For a direct connection, put the computer and controller on the same subnet. The module uses plain WebSocket (`ws://`) on port 80, so the authentication hash travels unencrypted. It uses operator access only.

An unset or empty variable uses an empty password. For separate passwords, give each controller its own environment variable, such as `PIXLITE_STAGE_LEFT` and `PIXLITE_STAGE_RIGHT`. The module saves the variable name and keeps the authenticated server path out of normal project saves. Check logs and diagnostic files for credentials before sharing them.

</details>

## Try a cue

Suppose **Available media** lists a scene called `Sunset`. Here's how to fade into it over one second.

1. Map **Play scene** to a button in Chataigne.
2. Set **Filename** to `Sunset.scn` and **Fade ms** to `1000`.
3. When you’re ready to change the lights, press the button. Check **Last command** for acknowledgement and **Media** for the controller’s reported selection.

For a playlist, use **Play playlist** with a filename such as `Evening.pl`. Replace these examples with files already on your controller. The module does not upload media or change controller configuration.

| To do this | Use these commands |
| --- | --- |
| Start playback | **Play scene** or **Play playlist** |
| Control playback | **Pause**, **Resume** or **Next playlist item** |
| Switch output | **Live**, **Blank** or **Freeze** |
| Update feedback | **Refresh status** or **Refresh media** |
| Sample temperature and CPU usage | **Read statistics** |

**Available media** groups scenes and playlists without their extensions. Use full filenames for timed cues. If you omit the extension and the list is over five seconds old, the first trigger refreshes the list. Trigger again within five seconds of the refresh to play.

**Read statistics** takes one sample. **Controller temperature** is in °C and **CPU usage** is a percentage. **Statistics age** shows seconds since the last sample, or `-1` if no valid sample is available.

## Troubleshooting

- **Not ready?** Check the address, operator access and password variable. After a connection fault, re-enable the instance and run **Verify connection** again.
- **Busy or waiting for fresh status?** Wait for **Ready**. The module handles one request at a time. If status is more than five seconds old, it blocks output commands. Use **Refresh status** to request an update.
- **Last command shows Unknown?** Check the controller directly before creating a fresh instance. The cue may already have run. Reopening a project with an unresolved command keeps playback commands blocked.

<details>
<summary>What the feedback means</summary>

**Pending** means the module is waiting for a reply. **Acknowledged** means the controller returned a matching response. **Rejected** means the controller reported an error. Check the lights separately to confirm physical output.

The module listens for status changes and requests an update after two seconds without status when idle. Requests time out after 1.8 seconds, with a separate three-second callback limit. Loading a project, connecting or reconnecting never sends an output command. The module never automatically retries a cue.

</details>

## Community

This is an [Advatek Community Labs](https://www.advateklighting.com/advatek-community-labs) project maintained by the community. For help, [join the Chataigne discussion](https://discord.com/channels/697400442027769998/1565677428406358088) or [report an issue](https://github.com/advatekcommunitylabs/PixLite-Mk3-Chataigne-Module/issues). Include your Chataigne version, controller model, firmware version and the message under **Connection**. Leave out passwords and authenticated URLs.

[MIT licence](LICENSE) · [Artwork credits](https://github.com/advatekcommunitylabs/PixLite-Mk3-Chataigne-Module/tree/8a926309e3183576ff61dd60d53d632f44992370/docs)
