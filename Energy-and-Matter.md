## Live Watts in Apple Home

With Matter turned on (Homebridge `v2.2` or above), the **EV Charger** tile is published over Matter as an outlet. It:

- turns charge now on and off, the same as the HomeKit tile
- shows the charger's live power in watts on the tile (iOS `27` or above)
- adds a running kWh total to the Home app's **Electricity** view

HomeKit accessories can't send these readings to the Home app, which is why Matter is used. The Car Connected sensor, Charging Schedule switch, Charger Problem sensor and Charge Current fan stay on HomeKit.

## The kWh Total

- OpenEO only reports the kWh of the current charging session.
- The plugin adds up every session into a lifetime total, and saves it in Homebridge's storage folder, so it carries on over restarts.
- It starts from zero the first time the plugin runs.

## Turning It On

1. You need Homebridge `v2.2` or above.
2. In the Homebridge UI, open **Settings** → **Matter Settings**, turn **Matter** on for the main bridge, and restart.
3. On the Homebridge UI **Status** page, find the Matter QR code. In the Home app, tap **+** → **Add Accessory** and scan it. This is a separate pairing from the HomeKit one, and your other accessories stay as they are.
4. The log then says the charger is published. If something is missing, the log says what.

- If the plugin runs as a child bridge, turn Matter on in its child bridge settings instead.
- Once EV Charger moves to Matter, the HomeKit outlet is removed so you don't get two tiles. Turn on *Also keep the HomeKit outlet when Matter is on* if you want both.
- If Matter can't be used, the plugin says why in the log and keeps the HomeKit outlet.
- The Home app shows watts only on tiles shown as an outlet. If you change the tile's *Show As* in the Home app, the watts disappear.
- Apple lists only directly paired devices by name in the Electricity view, so the charger adds to the home's total but isn't listed on its own.

## EV Charger Mode (Experimental)

Homebridge `v2.5` added Matter's proper EV charger device type. Set **Matter device type** to **EV charger (experimental)** to publish the charger as one.

⚠️ The Home app currently shows it as **not supported**, so keep **Outlet** for Apple Home. The mode may still be useful with other Matter apps, and is ready for when Apple adds EV chargers.

| EV charger feature | What it does |
| --- | --- |
| Charging state | Not plugged in, plugged in, charging, or fault, from OpenEO |
| Enable charging | Turns on charge now at the current asked for (6 A to 32 A). Less than 6 A is refused. |
| Enable charging until a time | Charges now, then turns charge now off at that time |
| Disable | Turns charge now off. If the schedule or solar charging is on, it turns those off too (Manual mode), so charging stops. |
| Charging mode | Manual (schedule and solar off), Timer schedule (schedule on), or Solar (OpenEO solar charging on) |
| Session | The current session's start, length and kWh |
| Power and energy | Watts, volts, amps and the lifetime kWh total |

- In this mode the HomeKit EV Charger outlet is always kept, so you never lose control.
- Changing between Outlet and EV charger removes one Matter accessory and publishes the other, so you'll need to add the new one in the Home app.
- On Homebridge older than `v2.5`, the plugin publishes the outlet instead, and says why in the log.
