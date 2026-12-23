<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->

## 1.10.0

- Base image update: jlesage/docker-chromium to v26.12.2
  - v26.12.2:
    - Updated Chromium to version 159.0.8154.58-r0.
    - Updated baseimage to version 4.15.4:
      - The underlying distro packages have been updated to get all security updates.

## 1.9.0

- Base image update: jlesage/docker-chromium to v26.12.1
  - v26.12.1:
    - Updated Chromium to version 158.0.8127.107-r0.
    - Updated baseimage to version 4.15.3:
      - Fixed web interface failing with an error when the browser reclaims an idle H.264 decoder.
      - Fixed web interface not painting the newest decoded full-screen frame.
      - Fixed web interface failing with an error when the browser window is resized.
      - The underlying distro packages have been updated to get all security updates.

## 1.8.1

- Fixed Chromium crashing and restarting when a page opens the file picker
  (e.g. an upload field), by allowing `net_admin` in the AppArmor profile so
  that GTK's sandboxed image loader can start (#148, thanks @thomasgregg).

## 1.8.0

- Base image update: jlesage/docker-chromium to v26.11.4
  - v26.11.4:
    - Updated baseimage to version 4.15.1:
      - Fixed issue that could affect application window display.
  - v26.11.3:
    - Updated baseimage to version 4.15.0:
      - Added web microphone support.
      - Added H.264 encoding support for a moving screen in the web interface.
      - Web audio sample rate is now 48000 Hz.
      - Web audio now skips near-silence.
      - The web interface now shows the browser's own mouse pointer.
      - Improved responsiveness of screen updates in the web interface.
      - Fixed one-pixel border showing above the main application window.
      - Fixed main window un-maximizing on Alt+drag.
      - Fixed web audio staying off after the web interface reconnects.
      - Fixed idle JPEG refresh delaying the next interaction.
  - v26.11.2:
    - Updated Chromium to version 158.0.8127.36-r0.
- Added new environment variable:
  - WEB_MICROPHONE: When set to 1, microphone support is enabled, allowing audio
    captured by the browser to be used by the application.

## 1.7.0

- Reverted GPU hardware acceleration (`video: true`, added in 1.6.1): it brought
  no noticeable improvement and caused higher CPU usage and sluggishness on some
  hosts (#138). The add-on uses software rendering again, as in 1.6.0.
- Base image update: jlesage/docker-chromium to v26.11.1.
  - Updated Chromium to version 156.0.8078.79-r0.

## 1.6.1

- GPU hardware acceleration: the add-on now requests video hardware access
  (`video: true`), so the X server can use the host GPU (`/dev/dri`) instead of
  software rendering (`llvmpipe`). Requires an open-source kernel driver
  (Intel `i915`, AMD `amdgpu` or `nouveau`); proprietary NVIDIA drivers are not
  supported. Hosts without a GPU are unaffected.

## 1.6.0

- Base image update: jlesage/docker-chromium to v26.10.1.
  - Updated Chromium to version 155.0.8059.84-r0.

## 1.5.1

- Base image update: jlesage/docker-chromium to v26.09.2.
  - Updated baseimage to version 4.14.0, bringing the following changes:
    - The web interface can now be installed as an application on a computer
      or phone.
    - Fixed host clipboard synchronization disabling itself.

## 1.5.0

- Base image update: jlesage/docker-chromium to v26.09.1.
  - Updated Chromium to version 152.0.7977.82-r0.

## 1.4.0

- Base image update: jlesage/docker-chromium to v26.08.3.
  - Updated Chromium to version 151.0.7922.173-r0.

## 1.3.1

- Base image update: jlesage/docker-chromium to v26.08.2.
  - Updated baseimage to version 4.13.2.

## 1.3.0

- Base image update: jlesage/docker-chromium to v26.08.1.
  - Updated Chromium to version 151.0.7922.108-r0.
  - Updated baseimage to version 4.13.1, bringing the following changes:
    - Host clipboard sync can now be controlled via environment variable and
      web UI toggle.
    - Improved reliability and security of the web interface.
    - Improved reliability and security of services.
- Added new environment variables:
  - WEB_HOST_CLIPBOARD_SYNC: Enable/disable synchronizing the host system
    clipboard with the application (Chromium-based browsers only).
  - WEB_AUTHENTICATION_ALLOW_INSECURE: Allow web authentication without
    SECURE_CONNECTION being enabled (not recommended, useful behind a reverse
    proxy that already terminates HTTPS).

## 1.2.0

- Base image update: jlesage/docker-chromium to v26.07.3.
  - Updated Chromium to version 150.0.7871.128-r0.
  - Added Chromium language packs.

## 1.1.0

- Base image update: jlesage/docker-chromium to v26.07.2.
  - Updated Chromium to version 150.0.7871.114-r0.
  - Updated baseimage to version 4.12.6, bringing the following changes:
    - Fixed regression causing container startup failure when the container engine
      automatically mounts files under `/run`.
    - Read-only filesystem support now requires exposing `/run` as a tmpfs.
- Removed the add-on's custom tmp-clear init script. It worked around the
  v26.07.1 startup failure on Home Assistant's bind-mounts, which baseimage
  4.12.6 now fixes upstream, so the stock script is used again.

## 1.0.0

- Initial Chromium add-on, based on jlesage/docker-chromium v26.07.1 (Chromium 149.0.7827.200-r0).
- Persists the Chromium profile to `/data` and stores downloads in `/share/chromium` so they
  survive add-on updates and restarts.
- Runs Chromium with its sandbox enabled (via the `SYS_ADMIN` capability), avoiding the
  `--no-sandbox` fallback and its "unsupported command-line flag" infobar.
- Ships a Home Assistant-tolerant tmp-clear init script so the add-on starts cleanly under the
  supervisor's `/tmp/run` bind-mounts.
- Ships a hardened AppArmor profile (capabilities scoped to what the init system and the
  Chromium sandbox need, plus mount and ptrace rules) instead of running unconfined.
