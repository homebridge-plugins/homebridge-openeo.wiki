## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `OpenEO` and install the `@homebridge-plugins/homebridge-openeo` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-openeo
```

## 2. Configure

If you use the Homebridge UI then a configuration screen will appear after installing the plugin, with the charger's live status and a button to find the charger on your network - no account or credentials are needed.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, your charger *should* be added to your Homebridge instance, with an EV Charger outlet, a Car Connected sensor, a Charging Schedule switch and a Charger Problem sensor.
