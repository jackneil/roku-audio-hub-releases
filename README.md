# Roku Audio Hub

[Download for Windows, Mac or Linux](https://jackmd.com/roku-audio-hub) · [All downloads and SHA-256 checksums](https://github.com/jackneil/roku-audio-hub-releases/releases/latest)

Use your computer as a remote control for your Roku. Launch a channel, pause a show or type a search. Turn on private listening to hear the TV through the headphones or speakers connected to your computer. The desktop app does all of that on its own.

Want to check the downstairs TV from bed or get the sound back from a laptop in another room? [Roku Home Hub](#add-the-home-hub-for-your-phone) gives everyone at home a shared dashboard and a remote they can open on their phones.

## Install the desktop app

- **Windows 10 or 11, x64.** Run `RokuAudioHub-Setup.exe`. Windows may ask for administrator approval to let the Roku send audio. For a portable copy, extract `RokuAudioHub-windows.zip` and keep the three programs together. Run `RokuAudioHub.exe`. The remote uses Microsoft Edge WebView2.
- **Mac, macOS 14.2 or newer.** Open the Apple menu and choose **About This Mac**. Download [Apple silicon](https://github.com/jackneil/roku-audio-hub-releases/releases/latest/download/RokuAudioHub-mac-arm64.dmg) for an Apple M-series chip or [Intel](https://github.com/jackneil/roku-audio-hub-releases/releases/latest/download/RokuAudioHub-mac-x86_64.dmg) for an Intel processor. The [universal download](https://github.com/jackneil/roku-audio-hub-releases/releases/latest/download/RokuAudioHub-mac.dmg) works on both. Open the disk image and drag Roku Audio Hub into Applications. Allow local network access when prompted. Look in the menu bar.
- **Ubuntu 22.04+, Debian 12+ and Raspberry Pi OS 12+.** Download `roku-audio-hub_amd64.deb` for an x64 PC or `roku-audio-hub_arm64.deb` for ARM64. Run `sudo apt install ./roku-audio-hub_amd64.deb` in your downloads folder, substituting your file name. Use a desktop with tray icons and install WebKitGTK 4.1 for the remote.
- **Other Linux distributions.** Download `roku-audio-hub-linux-x86_64.tar.gz` or `roku-audio-hub-linux-aarch64.tar.gz` and follow the instructions inside. You need glibc 2.35 or newer and ALSA.

The Windows installer and programs are signed. Apple has notarized the Mac app and all three disk images. To check a download, compare its SHA-256 digest with the matching line in `SHA256SUMS.txt` from the same release. Use `Get-FileHash` on Windows, `shasum -a 256` on macOS or `sha256sum` on Linux followed by the file name.

## Update the desktop app

Turn off **Listen here** and quit Roku Audio Hub before updating. On Windows, run the new installer or replace the whole portable folder. On Mac, drag the app into Applications and choose Replace. On Linux, install the new package for your processor or replace the files from the archive together. Open the app again and choose your TV.

If you use Roku Home Hub, updating the desktop app leaves the hub running. Use the [hub upgrade instructions](#stop-or-upgrade-the-hub) to update the hub separately.

## Start here

1. Turn on the Roku and connect your computer to the same network.
2. Choose **Remote** from the tray or menu bar and pick a Roku. Use the arrows and Enter to navigate. You can leave the sound on the TV.
3. On a Roku that supports private listening, switch on **Listen here**. The TV goes silent. Switch it off or quit the desktop app to put the sound back. Closing the remote window alone keeps the sound on your computer.

## Add the home hub for your phone

Run Roku Home Hub once for the whole house. After you set up phone access, save two bookmarks. The dashboard shows all your Rokus. The remote controls the one you pick. Both work with your laptop shut.

- **The TV is silent.** Open the dashboard. If the sound is going to a [connected computer](#show-computer-names), tap **Stop** next to its name. The app stops listening at its next check-in. **TV speakers on** restores the TV output. If an app reconnects directly, turn off **Listen here** in that app.
- **You left the TV on downstairs.** On TVs that support power control, pick the room on the remote and turn the TV off. Or choose **More** and set a sleep timer. The timer keeps running after you close the browser. If the hub can't confirm that the sound is back on the TV, it leaves the TV on. Restarting the hub clears the timer.
- **Two people want headphones for the same show.** [Set up shared listening](#share-one-tv-between-two-computers). Each person uses headphones connected to their own computer. The phone is the remote.

### Install on Linux

Use an always-on Linux PC (x64 or ARM64) or a 64-bit Raspberry Pi on the same network as your Rokus. Install Docker Engine and the Compose plugin. Leave ports 8770 and 8771 free.

Download [roku-home-hub-linux.tar.gz](https://github.com/jackneil/roku-audio-hub-releases/releases/latest/download/roku-home-hub-linux.tar.gz), verify it and run these commands in a private directory on the Linux host.

```sh
tar -xzf roku-home-hub-linux.tar.gz
cd roku-home-hub
sh install.sh
```

The first run needs internet access. On the Linux computer, open http://127.0.0.1:8771/ for the dashboard or http://127.0.0.1:8771/remote for the remote. These addresses only work on that computer. Keep the generated `.env` file private.

### Connect your phone

Everyone you let in can control every TV and see viewing activity. Limit access to trusted devices on your home network or VPN. Keep both ports off the public internet.

1. Give the Linux computer a private DNS name and a trusted HTTPS certificate. Use your own name in place of `roku.example.com` below.
2. On that computer, set up a private HTTPS reverse proxy to `http://127.0.0.1:8771`. Preserve the original Host header and replace any incoming X-Forwarded-For header with the client address. The included README has a Caddy example.
3. In `.env`, set `HUB_WEB_HOST=roku.example.com` using your hostname. Include the port if you use a nonstandard HTTPS port. Run `sh install.sh` again. The hostname replaces direct access by IP.
4. On your phone bookmark `https://roku.example.com/` and `https://roku.example.com/remote` with your hostname. Check that an untrusted device can't get in.

### Show computer names

Quit the desktop app. In its `config.json`, set `hub_url` to your private HTTPS address and `hub_token` to the value of `ROKU_HUB_TOKEN` in the hub's `.env`. Restart the app and turn on **Listen here**. Look for the computer's name under **Listening** on the dashboard. Only give the token to people you trust.

| Computer | Settings file |
| --- | --- |
| Windows | `%APPDATA%\roku-audio-hub\config.json` |
| Mac | `~/Library/Application Support/roku-audio-hub/config.json` |
| Linux | `~/.config/roku-audio-hub/config.json` |

### Share one TV between two computers

This takes extra network setup. The hub receives one private listening stream from a compatible Roku and sends a copy to each computer. The dashboard calls the shared Roku a **stand-in**.

1. Assign a second, unused local IP address to the Linux computer outside your router's DHCP pool. Keep it on the home network. Allow only trusted computers to reach that address on TCP 8060 and UDP 5150. The hub also needs UDP 40970 and 40971 from the Roku for the first shared TV.
2. Save the following as `compose.override.yaml` beside `compose.yaml`. Replace `YOUR_SERIAL` with the Roku serial number from **Settings > System > About** and `192.0.2.15` with the second address.

```yaml
services:
  hub:
    environment:
      HUB_STANDINS: '[{"roku":"YOUR_SERIAL","bind_ip":"192.0.2.15","name":"Den shared","fanout":true}]'
```

3. Run `sh install.sh` again. Check for **Den shared** under **Stand-ins** on the dashboard.
4. Quit the app on each computer. Add `"Den shared": "192.0.2.15"` with your second address to the `rokus` object in `config.json`. For a new file, use `{"rokus":{"Den shared":"192.0.2.15"}}` with your address. Keep any existing settings.
5. On each listening computer, allow incoming audio from the hub's second address on UDP ports 6970 and 6971. A firewall rule that only allows the Roku won't cover shared listening.
6. Restart both apps, select **Den shared** on each and turn on **Listen here**. To stop both streams, choose **TV speakers on** under **Stand-ins**. Choose **Resume private listening** there before you listen through the hub again.

### Stop or upgrade the hub

The hub keeps viewing activity on the Linux computer for 30 days. To stop it and keep the data, run `docker compose down` in the install directory.

For an upgrade, unpack the new version into a separate private folder. Copy your old `.env` into it. If you set up shared listening, copy `compose.override.yaml` too. Run `sh install.sh` in the new folder.

## Troubleshooting

- **No Roku in the list?** Choose **Refresh Roku list**. Check that the TV is awake and both devices can reach each other on the same local network.
- **Keys off?** Check **Settings > System > Advanced system settings > Control by mobile apps > Network access** on the Roku. Features vary by device.
- **No audio?** Check that your Roku supports private listening, then check the output device. A firewall must allow audio from the Roku on UDP ports 6970 and 6971.
- **TV still silent after a crash?** Reopen the app to restore the sound.

Search text travels across your local network in plain text. The desktop app checks GitHub for updates daily and opens the release page when you choose to update. You install each update yourself.

Roku Audio Hub is an independent project. Roku does not make or endorse it.

