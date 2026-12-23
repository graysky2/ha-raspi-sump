# Raspi-Sump for Home Assistant

Just a simple Home Assistant integration for [Raspi-Sump](https://github.com/alaudet/raspi-sump).

It appears under **Settings → Devices & Services**, creates sensor
entities, and includes a Lovelace card that reproduces the Raspi-Sump chart
inside your dashboard. I did this to replace `rest:` sensor that people have historically used
to pull readings into Home Assistant.

## Requirements

- Home Assistant **2025.2.0** or later
- A Raspi-Sump install, version **2.1.0 or later**, whose web interface is
  reachable from Home Assistant. Earlier versions do not have the
  `/api/status` endpoint this integration polls - see
  [Web Interface: JSON API](https://raspisumpdocs.linuxnorth.org/web-interface/#json-api).

## Installation

Either method works. Copying the files by hand needs nothing installed
beforehand; HACS is worth setting up only if you want update notifications.

### Via HACS

[HACS](https://www.hacs.xyz/) is a separate community project, not part of
Home Assistant. If you do not already have a **HACS** entry in your sidebar,
you would need to [install it first](https://www.hacs.xyz/docs/use/download/download/)
- use the manual method below instead unless you want it for other reasons.

With HACS installed:

1. Open **HACS** from the sidebar.
2. Click the **⋮** menu in the **top right corner** and select **Custom repositories**.
3. Add `https://github.com/graysky2/ha-raspi-sump` and set the type to **Integration**.
4. Download **Raspi-Sump**, then restart Home Assistant.

### Manually

Copy the `custom_components/raspi_sump` directory from this repository into
Home Assistant's configuration directory - the one containing
`configuration.yaml` - so that you end up with:

```
<config>/custom_components/raspi_sump/manifest.json
```

Where that directory lives depends on how Home Assistant was installed:

| Installation | Configuration directory | Getting files in |
| --- | --- | --- |
| Home Assistant OS / Supervised | `/config` | the **Samba share** or **Advanced SSH & Web Terminal** add-on |
| Container / Docker | whatever you mapped to `/config` | copy it on the host |
| Core (venv) | your `--config` directory | copy it directly |

Then restart Home Assistant: **Settings → System →** power icon (top right) **→
Restart Home Assistant**. A reload is not enough; a newly added integration
needs a full restart.

## Adding your sump pit

Go to **Settings → Devices & Services → Add Integration** and search for
**Raspi-Sump**.

| Field | Notes |
| --- | --- |
| Host | Hostname or IP of the Pi running Raspi-Sump |
| Port | `80` by default, or `443` when served over HTTPS |
| Uses HTTPS | Enable if the web interface is behind TLS |
| Verify SSL certificate | Turn off only for a self-signed certificate |
| Path prefix | Only when a reverse proxy serves Raspi-Sump under a subpath |

The address is verified before the entry is created. If Home Assistant reports
that the API version is unsupported, the Pi is running a Raspi-Sump release
that predates the `/api/status` endpoint - upgrade it.

The polling interval defaults to 60 seconds and can be changed under
**Configure** on the integration entry. There is nothing to gain from polling
faster than the `reading_interval` set in `raspisump.conf`.

## Entities

One device named **Raspi-Sump** is created, with a link back to the real web
interface on its device page.

| Entity | Description |
| --- | --- |
| `sensor.raspi_sump_water_level` | Depth of water in the pit |
| `sensor.raspi_sump_pit_full` | Water level as a percentage of `pit_depth` |
| `sensor.raspi_sump_level_min_today` | Lowest level recorded today |
| `sensor.raspi_sump_level_max_today` | Highest level recorded today |
| `sensor.raspi_sump_pit_empties_today` | Pump cycles today - only when `cycle_detection` is enabled |
| `sensor.raspi_sump_readings_today` | Number of readings taken today (diagnostic) |
| `sensor.raspi_sump_last_reading` | When the most recent reading was taken (diagnostic) |
| `sensor.raspi_sump_critical_level` | The configured `critical_water_level` (diagnostic) |
| `sensor.raspi_sump_pit_depth` | The configured `pit_depth` (diagnostic) |
| `binary_sensor.raspi_sump_critical` | On when the level has crossed `critical_water_level` |
| `binary_sensor.raspi_sump_service` | Whether `raspisump.service` is running (diagnostic) |

Levels are reported in centimetres or inches, matching the `unit` set in
`raspisump.conf`.

> **Which way is up:** Raspi-Sump records the **depth of water in the pit**,
> not the distance from the sensor down to the water - the value rises as the
> water rises. The critical binary sensor follows the same rule Raspi-Sump
> uses for alerts: it turns on above `critical_water_level` when
> `alert_when = high`, and below it when `alert_when = low`.

Entities report `unknown` when Raspi-Sump has no value for them (for example
before the first reading of the day), and `unavailable` when the web interface
cannot be reached at all.

Because these are ordinary sensor entities, they also show up on the device's
own page with Home Assistant's stock history graph - no Lovelace card
required:

![The Raspi-Sump device page in the Home Assistant app, showing the built-in stat tiles and history graph for the water level sensor](images/native-device-view.png)

## Phone alerts

The integration does not send notifications itself. It provides the entities,
and a Home Assistant automation sends the alert. The steps below use the free
[Home Assistant companion app](https://companion.home-assistant.io/) for
Android and iOS. No Home Assistant Link (formerly Home Assistant Cloud)
subscription or port forwarding is needed to receive alerts away from home.

Menu names match Home Assistant 2026.12. Log in with an administrator account,
as the **Tools** page is hidden from other users.

> **Keep a second alert path:** These alerts depend on Home Assistant, your
> network and your internet connection all being up. Consider leaving
> Raspi-Sump's own alerts enabled as a backup.

### 1. Add your phone to Home Assistant

Skip to step 2 if you already use the companion app on this phone.

1. Connect the phone to your home network.
2. Install **Home Assistant** from the Play Store or App Store and open it.
3. Tap **Connect to my Home Assistant server** and select your server when it
   appears. If it is not found, tap **Enter address manually** and enter the
   address you use in a browser, for example
   `http://homeassistant.local:8123`.
4. Log in with your Home Assistant username and password.
5. Enter a name for the phone when asked. Choose something easy to recognize,
   such as `Pixel 9`, as the notify action in step 2 is named after it.
6. Answer the location prompts as you prefer. These alerts do not use your
   location.
7. Allow notifications when prompted. On iOS, also allow **critical
   notifications** so that the alert sounds when the phone is muted.
8. Restart Home Assistant: **Settings → System →** power icon (top right) **→
   Restart Home Assistant**. This registers the phone's notify action.

Repeat these steps for each phone that should receive alerts.

### 2. Find your phone's notify action

1. Go to **Settings → Tools → Actions**.
2. Open the **Action** dropdown and search for `mobile_app`.
3. Note the action named after your phone. A phone named `Pixel 9` is listed as
   `notify.mobile_app_pixel_9`.

The action uses the name given to the phone in the app, which may not be its
model. If you do not recognize it, open the companion app on the phone and
check **Settings → Companion app**.

### 3. Add the high water alert

1. Go to **Settings → Automations & scenes → Create automation → Create new
   automation**.
2. Click the **⋮** menu in the top right corner and select **Edit in YAML**.
3. Replace the contents with the following, changing
   `notify.mobile_app_your_phone` to the name from step 2. Note that the "volume" runs for 0-1.0 and 1.0 is pretty damn loud. Adjust it to something less like 0.3 if you do not want that level of alert.
4. Click **Save**.

```yaml
alias: Sump pit critical
triggers:
  - trigger: state
    entity_id: binary_sensor.raspi_sump_critical
    to: "on"
    for: "00:02:00"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: Sump pit alert
      message: >-
        Water level is
        {{ states('sensor.raspi_sump_water_level', with_unit=True) }}.
      data:
        ttl: 0
        priority: high
        channel: alarm_stream
        push:
          sound:
            name: default
            critical: 1
            volume: 1.0
```

### 4. Add the monitoring down alert

The high water alert cannot fire when Home Assistant has lost contact with the
Pi. Create a second automation the same way to cover that case:

```yaml
alias: Sump monitoring down
triggers:
  - trigger: state
    entity_id: binary_sensor.raspi_sump_critical
    to: "unavailable"
    for: "00:10:00"
  - trigger: state
    entity_id: binary_sensor.raspi_sump_service
    to: "off"
    for: "00:10:00"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: Sump monitoring is down
      message: Home Assistant is not receiving readings from Raspi-Sump.
```

To alert more than one phone, repeat the whole `- action:` block in each
automation with the other phone's notify action.

### 5. Test both alerts

Open each automation, click the **⋮** menu and select **Run actions**. Your
phone should receive the notification within a few seconds.

This tests delivery only, not the triggers. To test the high water alert from
end to end, temporarily set `critical_water_level` in `raspisump.conf` below
the current water level (above it when `alert_when = low`) and restart
`raspisump.service`. The alert should arrive in about three minutes. Restore
the original value and restart the service afterwards. Raspi-Sump's own alerts
may also fire during this test.

## The Lovelace card

The integration serves and registers its own card, so there is no resource to
add by hand. After a restart, **Raspi-Sump** appears in the card picker.

```yaml
type: custom:raspi-sump-card
```

All options:

```yaml
type: custom:raspi-sump-card
title: Sump Pit          # heading (default "Raspi-Sump")
show_stats: true         # stat tiles under the chart (default true)
height: 320              # chart height in pixels
entry_id: null           # only when several Raspi-Sump instances are configured
device_id: null          # restrict the stat tiles to one device
```

The card draws the same uPlot chart as the web interface, including the
critical-level threshold line, and follows your Home Assistant theme. Use
**‹** and **›** to page back through previous days, **Today** to return, and
**PNG** to download the chart.

The card does not talk to the Pi directly - it asks Home Assistant, which holds
the connection details. Nothing about your Raspi-Sump install is exposed to the
browser.

![The custom Raspi-Sump Lovelace card, reproducing the uPlot chart from the Raspi-Sump web interface](images/lovelace-card.png)

### Example dashboard

```yaml
views:
  - title: Sump Pit
    cards:
      - type: custom:raspi-sump-card
        title: Sump Pit

      - type: gauge
        entity: sensor.raspi_sump_pit_full
        name: Pit full
        min: 0
        max: 100
        severity:
          green: 0
          yellow: 50
          red: 75

      - type: entities
        entities:
          - binary_sensor.raspi_sump_critical
          - sensor.raspi_sump_water_level
          - sensor.raspi_sump_level_max_today
          - sensor.raspi_sump_last_reading
          - binary_sensor.raspi_sump_service
```

## Migrating from a REST sensor

If you previously polled Raspi-Sump with a `rest:` sensor:

1. Add the integration as described above and confirm the new entities report
   sensible values.
2. Delete the `rest:` block from `configuration.yaml` and restart Home
   Assistant.
3. Point your automations and dashboards at the new entities.

To avoid editing automations, you can instead rename the new entity to match
the old one: open the entity, click the ⚙ icon, and change its **Entity ID**.
Do this only after the old REST sensor has been removed, or the two will
collide.

Historical data recorded under the old entity stays with the old entity ID. If
you want long-term statistics to carry over, rename the new entity to the old
ID rather than adopting a new one.

## Troubleshooting

**The integration cannot connect.** Check that Home Assistant can reach the web
interface: `curl https://<pi>/api/status` from the Home Assistant host. A
self-signed certificate needs **Verify SSL certificate** turned off.

**`Pit empties today` is missing.** Cycle detection is off by default. Set
`cycle_detection = yes` in the `[experimental]` section of `raspisump.conf`,
restart `raspisump.service`, then reload the integration.

**No `notify.mobile_app` action is listed for your phone.** Check that
notifications are allowed for Home Assistant in the phone's own settings, open
the companion app once, then restart Home Assistant. Logging in through the
phone's browser does not register the phone; it has to be the app.

**The card does not appear in the picker.** Do a hard refresh of the browser
(Ctrl-Shift-R). The card is loaded from `/raspi_sump_static/` with a version
query string, so a restart plus a refresh is enough after an upgrade.

**Levels are labelled in the wrong unit.** The unit is read once when entities
are created. After changing `unit` in `raspisump.conf`, reload the integration
entry.

## Relationship to Raspi-Sump

This integration is maintained separately from
[alaudet/raspi-sump](https://github.com/alaudet/raspi-sump) - it is a client
of the appliance's `/api/status` endpoint, not part of that project. Issues
with this integration or the Lovelace card belong here; issues with the
Raspi-Sump appliance itself (readings, alerts, the web interface) belong in
[its own tracker](https://github.com/alaudet/raspi-sump/issues).

## License

Apache-2.0, matching Raspi-Sump.
