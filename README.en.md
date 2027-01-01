[QUVAN](https://quvan.sk/) &nbsp; / &nbsp; [Slovenčina](./README.md) &nbsp;·&nbsp; **English**

# Sinq

**Back up your game saves and pick up where you left off on another PC, without an account.**

Windows &nbsp; · &nbsp; Pre-release 0.2.29

[Release notes and download](https://github.com/QUVAN-Labs/Sinq/releases/tag/0.2.29) &nbsp;·&nbsp; [Report an issue](https://github.com/QUVAN-Labs/Sinq/issues)

> [!WARNING]
> **Copy your local backups outside the Sinq folder before reinstalling.** The 0.2.29 installer clears local Sinq backups, settings and device pairings. Your original game saves stay in place. Cloud data is not automatically deleted. This installer is unsigned.

## Features

- **Background backups.** Sinq watches the game folders you select even after you close the window. Local backups work offline.
- **Device pairing.** Sinq Pair connects two PCs with a six-digit, single-use code. Sinq Cloud retries transfers after a connection drops.
- **Version history.** Open **Settings** to start a manual backup or restore an older save to a new folder.

![Game library, devices, settings and pairing in four Sinq themes](./prehlad.png)

*Four Sinq themes with sample data.*

## Getting started

1. Open `Sinq-Setup-0.2.29.exe` under **Assets**. After a reinstall, add your games and pair your PCs again.
2. Select a game from the catalog or choose its save folder. Use the same game name and Sinq version on both PCs.
3. On the first PC, open **Devices → Show code**. On the second, select **Enter code** and enter the code within 20 minutes. Keep both windows open during pairing.
4. Close the game after playing. Wait for sync to finish before launching it on the other PC.

## Requirements and limits

Pairing and sync require internet access and an available Sinq Cloud service. Release 0.2.29 passed local protocol tests. The live cloud service was not tested for this release.

<details>
<summary>How Sinq chooses a version and handles your data</summary>

The most recent file modification time determines which version wins. Sinq transfers an entire save folder and keeps the previous local copy in history. If timestamps match but contents differ, Sinq keeps both versions as a conflict. Keep the clocks on both PCs accurate. An open file can delay the transfer.

According to the documentation, Sinq encrypts backups before upload. Private keys stay on your PC. Removing a device revokes its future access to the service, but local copies remain on that device. New uploads fail if the cloud storage limit is reached.

</details>

[Archived technical notes in Slovak](https://github.com/QUVAN-Labs/Sinq/blob/14bab61a15d7fb153dc009ae714edef56ca5eb12/README.md)

## Support

Include your Sinq and Windows versions, the game title and steps to reproduce the issue. Remove pairing codes, keys and personal information from logs.

[GitHub Issues](https://github.com/QUVAN-Labs/Sinq/issues) &nbsp;·&nbsp; [support@quvan.sk](mailto:support@quvan.sk)

---

<sub>[QUVAN](https://github.com/QUVAN-Labs) &nbsp; / &nbsp; [All apps](https://quvan.sk/)</sub>
