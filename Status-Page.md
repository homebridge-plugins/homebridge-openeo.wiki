## Status Page

In the Homebridge UI, open **Plugins**, then on **Homebridge OpenEO** choose **⋮** → **Plugin Config**. Above the usual settings, the page shows:

- the charger's live state: charging, car connected, idle or offline, with any problem shown in red
- the power, current and voltage, this session's kWh, and the plugin's lifetime kWh
- whether charge now, the schedule and solar charging are on
- the last 10 charging sessions from OpenEO, with the date, kWh, charging time and cost

The page refreshes by itself while it is open.

## Finding the Charger

- Leave **Charger address** blank and the plugin finds the charger by itself. It first tries `openeo.local`, then asks the 254 addresses nearest to Homebridge's own for OpenEO's status page. On a bigger network, add the rest under **Extra subnets to search**.
- If the charger is on another subnet or VLAN, add that subnet under **Extra subnets to search**, for example `192.168.20.0/24`.
- The **Search** button on the status page does the same search, and lists the chargers it finds. For another subnet, type it in the box next to the button. **Use this** saves that charger's address - restart Homebridge afterwards. With an address set, the plugin no longer searches by itself if the address changes.
- With **Charger address** blank, the address found is remembered. If the charger goes missing for more than 2 minutes, for example because it got a new address, the plugin searches again (at most every 5 minutes).
- A fixed IP address is still the most reliable choice.
