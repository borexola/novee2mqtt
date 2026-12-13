# Changelog

## 0.0.6

### Changed

- Updated Microsoft.Data.Sqlite to 11.0.1.

### Fixed

- When Govee's cloud was slow to answer, the bridge mistook the timeout for a
  shutdown. Polling and the hourly cloud refresh could stop until a restart, and
  a timeout at startup made the bridge exit as if it had finished normally, so
  it was not restarted. A timeout is now logged as an error and retried.
- A malformed LAN scan reply from another device on the network was logged as an
  error. It is now ignored.

## 0.0.5

### Added

- Bluetooth control now supports encrypt version 2, the AES-GCM session that
  newer firmware such as the H66A1 uses.

- A **Keep connected** switch on the card of any light reached over Bluetooth. The
  bridge stays connected to that light, so commands run almost instantly, and
  reconnects if the link drops. Hover over it for what it costs: the Govee app
  cannot reach the light over Bluetooth while it is on.

### Changed

- Bluetooth connections now stay open for 10 minutes after the last command,
  because connecting is what makes a command slow. New option
  `bluetooth_idle_seconds` changes this. The Govee app cannot reach a light over
  Bluetooth while the bridge holds it.

### Fixed

- After an update, a browser could reuse the old control panel page with the new
  script, which left the panel stuck on `connecting`. Browsers now check for a
  new page, and a stale page no longer stops the panel from starting.
- Panel buttons could show a 504 error and flip back while a Bluetooth connection
  was slow. The bridge now answers within 12 seconds, finishes the command in the
  background, and the panel keeps showing what you pressed.
- A failed Bluetooth command on a light the cloud reports offline showed the
  cloud's "Device is offline" error instead of what actually went wrong.
- Bluetooth names without a separator, such as `GVH6008979D`, were not recognised
  as Govee devices, so those lights were missing from the scan.
- The scan called lights on the LAN "not one of your account's devices".

## 0.0.4

Controls lights that Govee's cloud cannot reach, over the Bluetooth adapter on
the Home Assistant host.

### Changed

- The add-on now asks for access to the host's D-Bus and ships its own AppArmor
  profile, because the default one refuses D-Bus calls. The profile is the
  default's rules plus BlueZ.

### Added

- Bluetooth control of power, brightness, colour and colour temperature for
  lights that have no LAN API and no route to Govee's cloud, such as a bulb kept
  on a network without internet access, including firmware that encrypts its
  Bluetooth traffic. Scenes and segments still need the cloud. The add-on
  now requests D-Bus access to the host's BlueZ daemon; the light must be within
  range of the Home Assistant host's adapter. New options `bluetooth`,
  `bluetooth_adapter`, `bluetooth_prefer`, `bluetooth_addresses` and
  `bluetooth_profile`, a Bluetooth scan button in the control panel that shows
  what is in range, and `ble-scan` and `ble-control` commands for the same from
  a shell.

## 0.0.3

### Added

- The control panel is available in the Home Assistant sidebar, served through
  ingress, so it works from the mobile app and over remote access. The panel
  needs the bridge on port 8056.

### Fixed

- The control panel showed loading placeholders forever when no devices had
  been found, instead of explaining what to configure.

## 0.0.2

Makes the bridge cheaper on Govee's rate-limited API, more resilient to cloud
outages, and kinder to Home Assistant's database.

### Fixed

- Scene lists were re-fetched from the Platform API on every device state
  change, which could exhaust the daily request quota on installs with more than
  a dozen LAN lights, and stalled commands for up to 10 seconds on networks with
  no internet route. State changes now publish without touching the cloud.
- The `Status` diagnostic sensor republished its attributes (with fresh
  timestamps) every minute for every LAN device, adding a new row to the Home
  Assistant recorder each time. Attributes are now only republished when
  something other than a timestamp changed.
- Command-line flags for the MQTT port, HTTP port, discovery prefix and
  temperature scale were overridden by the matching environment variables.
- Changing the Govee account or API key could keep serving the previous
  account's cached device list and tokens until they expired.
- Picking the blank entry in a light's effect list logged an error instead of
  clearing the remembered scene.
- Commands and status packets could be applied out of order under load.
- A device that stopped answering on the LAN was never polled through the cloud
  again; it is now checked hourly.

### Added

- Cloud APIs that fail at startup (Govee's login endpoint is quick to return
  "too many requests") are retried in the background with backoff instead of
  staying off until a restart.
- Device lists are re-read hourly, so devices added in the Govee app appear
  without restarting the add-on.
- Platform API rate limiting is honoured: a 429 pauses further calls for the
  time Govee asks, and server errors are retried once.
- The REST control endpoints accept `POST` as well as `GET`.

### Changed

- Scene lists are refreshed every six hours instead of every five minutes.
- Home Assistant is only re-registered on its `online` status, not on `offline`.
- The cache file is created readable by the add-on user only, and expired
  entries are cleaned up on start.

## 0.0.1

Initial release.
