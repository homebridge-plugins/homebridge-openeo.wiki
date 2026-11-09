⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "EV Charger",
   "platform": "OpenEO"
}
```

- ⚠️ The `"platform": "OpenEO"` line **must not** be changed
- No credentials are needed - OpenEO has no login. Leave the charger address blank and the plugin finds the charger on your network by itself, or enter its IP address (more reliable if the charger is on another subnet or VLAN).

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `host` | `string` | - | Leave blank to find the charger automatically, or enter its IP (e.g. 192.168.1.50). A fixed IP is more reliable across VLANs. |
| `discoverySubnets` | `string` | - | Only used when the address is blank. Add the charger's subnet if it's on a different VLAN (comma-separated). |
| `matter` | `boolean` | `true` | Needs Homebridge 2.2+ with a 'matter' block on this bridge (child bridge recommended). The charger appears as a Matter outlet whose power and kWh show in Apple Home's Energy view. Falls back to a HomeKit outlet automatically. |
| `matterDeviceType` | `string` | `outlet` | EV charger uses Matter's proper EV charger type: charging on/off, current limit, charging mode (manual / timer / solar), session energy and faults. Apple Home currently shows it as 'not supported', so keep Outlet for Apple Home - the HomeKit on/off outlet is kept alongside. Changing this means re-adding the Matter accessory in the Home app. |
| `hapOutletWithMatter` | `boolean` | `false` | Usually off - otherwise you get two charger tiles. |
| `pollInterval` | `number` | `10` | Poll interval (seconds) |
| `defaultAmps` | `number` | `32` | Used when turning charging on if OpenEO has no manual current set yet. |
| `exposeCarSensor` | `boolean` | `true` | Show 'Car Connected' sensor |
| `exposeScheduleSwitch` | `boolean` | `true` | Turns OpenEO's timer schedules on/off. |
| `exposeCurrentControl` | `boolean` | `false` | HomeKit has no amps control, so this appears as a fan: speed % = current out of 32A (min 6A). |
| `exposeEnergy` | `boolean` | `true` | Show power & energy (Eve app) |
| `exposeFaultSensor` | `boolean` | `true` | A contact sensor that opens if the charger reports a mains fault or goes offline. Turn on its notifications in the Home app. |
| `offlineAlertMinutes` | `number` | `5` | Report offline after (minutes) |
| `timeout` | `number` | `5` | Request timeout (seconds) |
