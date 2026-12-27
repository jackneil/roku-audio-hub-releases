# Roku Audio Hub

[Download for Windows, Mac or Linux](https://jackmd.com/roku-audio-hub) · [Latest files and SHA-256 checksums](https://github.com/jackneil/roku-audio-hub-releases/releases/latest)

Use your computer as a remote control for your Roku. Launch a channel, pause a show or type a search. Turn on private listening to hear the TV through the headphones or speakers connected to your computer.

## Install the desktop app

- **Windows 10 or 11, x64.** Run `RokuAudioHub-Setup.exe`. Windows may ask for administrator approval to let the Roku send audio. For a portable copy, extract `RokuAudioHub-windows.zip` and keep the three programs together. Run `RokuAudioHub.exe`. The remote uses Microsoft Edge WebView2.
- **Mac, macOS 14.2 or newer.** Open `RokuAudioHub-mac.dmg` and drag Roku Audio Hub into Applications. Allow local network access when prompted. The app runs natively on Apple silicon and Intel. Look in the menu bar.
- **Ubuntu 22.04+, Debian 12+ and Raspberry Pi OS 12+.** Download `roku-audio-hub_amd64.deb` for an x64 PC or `roku-audio-hub_arm64.deb` for ARM64. Run `sudo apt install ./roku-audio-hub_amd64.deb` in your downloads folder, substituting your file name. Use a desktop with tray icons and install WebKitGTK 4.1 for the remote.
- **Other Linux distributions.** Download `roku-audio-hub-linux-x86_64.tar.gz` or `roku-audio-hub-linux-aarch64.tar.gz` and follow the instructions inside. You need glibc 2.35 or newer and ALSA.

The Windows installer and programs are signed. Apple has notarized the Mac app and disk image. To check a download, compare its SHA-256 digest with the matching line in `SHA256SUMS.txt` from the same release. Use `Get-FileHash` on Windows, `shasum -a 256` on macOS or `sha256sum` on Linux followed by the file name.

## Start here

1. Turn on the Roku and connect your computer to the same network.
2. Choose **Remote** from the tray or menu bar and pick a Roku. Use the arrows and Enter to navigate. You can leave the sound on the TV.
3. On a Roku that supports private listening, switch on **Listen here**. The TV goes silent. Switch it off or quit the desktop app to put the sound back. Closing the remote window alone keeps the sound on your computer.

## Add the home hub for your phone

The desktop app works on its own. To add a dashboard and a phone remote, use an always-on Linux PC or a 64-bit Raspberry Pi with Docker Engine and the Compose plugin.

Download [roku-home-hub-linux.tar.gz](https://github.com/jackneil/roku-audio-hub-releases/releases/latest/download/roku-home-hub-linux.tar.gz), verify it and run these commands in a private directory on the Linux host.

```sh
tar -xzf roku-home-hub-linux.tar.gz
cd roku-home-hub
sh install.sh
```

The first run needs internet access. Open http://127.0.0.1:8771/ on that computer to see the dashboard, or http://127.0.0.1:8771/remote for the remote. The included README covers upgrades and phone setup through a private HTTPS reverse proxy. Each admitted device can control every TV. Keep both ports off the public internet and keep the generated .env file private.

Phone control leaves private listening on your computer. The hub stores viewing activity on the Linux host for 30 days. To stop it while keeping the data, run `docker compose down` in the install directory.

## Troubleshooting

- **No Roku in the list?** Choose **Refresh Roku list**. Check that the TV is awake and both devices can reach each other on the same local network.
- **Keys off?** Check **Settings > System > Advanced system settings > Control by mobile apps > Network access** on the Roku. Features vary by device.
- **No audio?** Check that your Roku supports private listening, then check the output device. A firewall must allow audio from the Roku on UDP ports 6970 and 6971.
- **TV still silent after a crash?** Reopen the app to restore the sound.

Search text travels across your local network in plain text. The desktop app checks GitHub for updates daily and opens the release page when you choose to update. You install each update yourself.

Roku Audio Hub is an independent project. Roku does not make or endorse it.

