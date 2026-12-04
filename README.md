# Pinchflat-NGX for Home Assistant

Run [Pinchflat-NGX](https://github.com/TheBadFella/Pinchflat-NGX), a self-hosted YouTube media downloader, directly on Home Assistant OS (HAOS).

This unofficial Home Assistant app (formerly called an add-on) uses the upstream Pinchflat-NGX container image and integrates it with the Home Assistant Supervisor. No separate Docker host, HACS installation, or custom update scripts are required.

## Features

- Automatically download videos from YouTube channels and playlists.
- Download audio-only versions for offline listening.
- Generate podcast RSS feeds for apps such as Podcast Addict.
- Configure download quality, file naming, SponsorBlock and retention policies through the Pinchflat web interface.
- Manage installation, updates and app configuration backups through Home Assistant.
- Use persistent storage for configuration and downloaded media.
- Run on ARM64 (`aarch64`) and AMD64 (`amd64`) systems.

## Installation

Requires Home Assistant OS with a supported architecture and sufficient storage for your downloads.

1. Open **Settings → Apps → App store** in Home Assistant.
2. Open the three-dot menu in the top-right corner and select **Repositories**.
3. Add this repository:

   ```text
   https://github.com/SirShrimp/ha-pinchflat-ngx
   ```

4. Find **Pinchflat-NGX** in the app store and click **Install**.
5. Start the app and click **Open web UI**.

The web interface is available by default at `http://homeassistant.local:8945`. Replace the hostname with your Home Assistant IP address if necessary.

## Example: turn a YouTube playlist into a podcast

1. Create an unlisted YouTube playlist.
2. In Pinchflat, create a media profile with **Audio Only** as the preferred resolution.
3. Add the playlist URL as a source and assign your media profile to it.
4. Copy the RSS feed URL from the source once the first download is available.
5. Add the feed to Podcast Addict or another podcast client that supports custom RSS feeds.

New videos added to the playlist will be picked up during subsequent indexing runs and made available through the same RSS feed. All configuration is handled through the Pinchflat web interface.

Only download content that you have permission to download.

## Storage and networking

| Setting | Default |
| --- | --- |
| Web UI and RSS | TCP port `8945` |
| App configuration and database | Persistent app configuration directory, mounted at `/config` |
| Downloaded media | `/media/pinchflat/` on Home Assistant |
| Container media path | `/downloads/pinchflat/` |
| Time zone | `Europe/Berlin` |

Downloaded media can be accessed through Home Assistant's media share, for example using the Samba Share app. Configuration and media persist across app updates. Back up downloaded media separately if needed; it is not necessarily included in an app backup.

The web interface and RSS endpoints are intended for use on a trusted local network. Do not expose port 8945 directly to the internet. Home Assistant Ingress is not supported by this wrapper.

## Updates

Updates are delivered through the native Home Assistant update mechanism. A GitHub Actions workflow checks for new stable upstream releases every six hours and updates the app definition when the matching container image is available for both supported architectures. No custom container images are built.

When a new version is available, install it through **Settings → Updates** in Home Assistant. Automatic installation can also be enabled through Home Assistant's update controls where available.

## Support and contributions

This is an independent community wrapper, not an official Pinchflat-NGX or Home Assistant project.

- For app installation, storage mapping or Home Assistant-specific update issues, [open an issue in this repository](https://github.com/SirShrimp/ha-pinchflat-ngx/issues).
- For download failures, YouTube compatibility or Pinchflat functionality, refer to the [upstream Pinchflat-NGX project](https://github.com/TheBadFella/Pinchflat-NGX).
- For further configuration options, see the [upstream wiki](https://github.com/TheBadFella/Pinchflat-NGX/wiki).

Contributions and pull requests are welcome.

## Project status

The app definition is based on a working local HAOS installation on a Raspberry Pi 4 (ARM64). The repository-based installation, automated release synchronization and AMD64 operation have not yet been tested on a live system.

## Credits

All credit for the downloader and web interface goes to the [Pinchflat-NGX contributors](https://github.com/TheBadFella/Pinchflat-NGX) and the original [Pinchflat project](https://github.com/kieraneglin/pinchflat). This repository only provides the Home Assistant app definition and automated upstream version synchronization.
