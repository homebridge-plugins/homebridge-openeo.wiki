## Supported Chargers

The plugin works with these EO chargers, once they run [OpenEO](https://github.com/minceheid/openeo):

- EO Mini Pro 2
- EO Smart Home Hub

It does **not** work with:

- EO's original software - EO's app and cloud service have closed, and the plugin only talks to OpenEO
- the EO Mini Pro 3

To put OpenEO on your charger, follow the instructions on the [OpenEO project page](https://github.com/minceheid/openeo).

## What You Get in the Home App

| Tile | Type | What it does |
| --- | --- | --- |
| **EV Charger** | Outlet | **On** turns on OpenEO's *charge now*. **Off** hands charging back to your schedule (or solar). It shows *In Use* while the car is actually charging. The Eve app also shows the power, voltage, current and this session's kWh. |
| **Car Connected** | Occupancy sensor | Detected while a car is plugged in. Useful for automations, for example "when the car is plugged in after 11pm, turn on EV Charger". |
| **Charging Schedule** | Switch | Turns OpenEO's timer schedules on or off. |
| **Charger Problem** | Contact sensor | **Opens** if the charger reports a mains fault, or has been offline for longer than *Report offline after* (5 minutes by default). Turn on its notifications in the Home app to get an alert. |
| **Charge Current** | Fan (off by default) | The fan speed is the charging current: 50% is 16 A, 100% is 32 A, and the lowest is 6 A. |

- With Matter turned on, the EV Charger tile comes from Matter instead, with live watts - see [[Energy and Matter]].
- Every tile except EV Charger can be hidden in the plugin settings.

## How OpenEO Decides to Charge

- OpenEO charges at the **highest** current that any of its parts asks for.
- So with **EV Charger** on, the car charges whatever the schedule says.
- With it off, the schedule (if it is on) or solar charging decides.
- The plugin changes the same settings as OpenEO's own home page (`switch:on`, `switch:amps` and `scheduler:enabled`), so a change in one shows in the other.

## Things to Know

- If the charger can't be reached, its HomeKit tiles show **No Response** until it is back. With Matter, the EV Charger tile keeps its last on/off state and its watts go blank. The Charger Problem sensor keeps working, so it can tell you.
- If you show the Charge Current fan, it shares its on/off with EV Charger. Asking Siri to "turn off all the fans" would then stop charging.
- OpenEO has no login: anyone on your home network can control the charger. Keep it on a network you trust.
