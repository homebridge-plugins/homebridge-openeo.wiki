## Common Errors

### No OpenEO charger found

The plugin searched the network and didn't find the charger.

- Check the charger is on and running OpenEO.
- If it is on another subnet or VLAN, add that subnet under **Extra subnets to search**, or enter the charger's IP address as the **Charger address**.
- To check Homebridge can reach the charger, run this on the Homebridge machine (with your charger's address). It should print some JSON:

```bash
curl http://192.168.1.50/getstatus
```

### Lost contact with OpenEO charger

The plugin could reach the charger before, and now can't. The HomeKit tiles show **No Response** until it is back.

- Check the charger is on, and still has the same IP address. A fixed address (a DHCP reservation on your router) stops this happening.
- If the address is blank, the plugin searches for the charger again after 2 minutes.
- The **Charger Problem** sensor opens if the charger is still offline after *Report offline after* (5 minutes by default).

### Matter is not enabled on this bridge

This is a note, not an error. The plugin is using HomeKit only. To get live watts in the Home app, turn Matter on for the bridge - see [[Energy and Matter]].

### EV charger device type needs Homebridge 2.5 or later

The experimental EV charger mode needs Homebridge `v2.5` or above. Until then the plugin publishes the charger as a Matter outlet.

### The Home app says the EV charger is not supported

This is expected: the Home app doesn't show Matter EV chargers yet. Set **Matter device type** back to **Outlet**, then add the outlet in the Home app.

### Charging stopped when I asked Siri to turn off the fans

The **Charge Current** tile is shown as a fan, because HomeKit has no tile for a current. It shares its on/off with EV Charger, so turning off all the fans also stops charging. Hide the Charge Current tile in the settings if this is a problem.
