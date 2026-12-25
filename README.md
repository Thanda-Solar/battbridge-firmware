# BattBridge firmware

[Latest release and downloads](https://github.com/Thanda-Solar/battbridge-firmware/releases/latest) · [Release history](https://github.com/Thanda-Solar/battbridge-firmware/releases) · [Update manifest](latest.json)

This repository distributes signed application updates for provisioned BattBridge v1.0.0 boards. It contains two firmware profiles. The onboard page selects the one already in use.

| Profile | Purpose |
| --- | --- |
| Inline | Single battery master on CAN1 with passthrough to CAN3 |
| Listen only | Passive CAN monitoring without transmission |

## Update from a browser

Use the local board interface on HTTPS port 8443. The browser needs access to both the board and GitHub. An older installation without a **Firmware** tab needs a private commissioning update first. The first supported version is 0.5.5.

**An inline update interrupts CAN forwarding and can interrupt power.** Schedule a maintenance window. Stay on site with stable power and a recovery plan before confirming.

Starting with a board **already running 0.5.10**, a healthy inline bridge continues forwarding while the board writes and verifies the signed upload. Switching images and restarting still interrupt the link. An older version may stop before receiving the file, including during the upgrade to 0.5.10. Inline 0.5.10 requires the v1.0.0 N8R2 module's working 2 MiB quad PSRAM.

1. Sign in and open **Firmware**. Compare the installed version with the latest compatible release.
2. Choose **Download and upgrade**. The browser checks the file and its signature. To keep a local copy without installing, choose **Save file**.
3. Review the version and warning. **Upgrade and restart** sends the verified file to your board.
4. Leave the page open until the board restarts and confirms the version. Reload the page and check **Diagnostics**. If the result is uncertain, check the running version and link before retrying.

## Files and compatibility

Each version directory holds two signed OTA applications and a SHA256SUMS file. The same files are available under GitHub Releases. To verify a local copy, download the two applications and SHA256SUMS into one folder and run `shasum -a 256 -c SHA256SUMS` from that folder. A checksum alone cannot establish who signed a file.

These applications require an existing device identity, compatible bootloader and matching signing key. They preserve the commissioned profile. They cannot be used as USB factory images or to change the board's role.

Keep device credentials, private builds and diagnostic captures out of public issues.
