# ir_blaster_web

Web remote for a Tasmota-flashed IR blaster. Single HTML file, no framework, no build step. Open it in a browser and you're done.

Built around the RSH-Smart-IR V6 (ESP8266 + TuyaMCU IR MCU) but should work with anything Tasmota can talk to over serial IR.

---

## Requirements

- IR blaster flashed with Tasmota
- Mosquitto (or any MQTT broker) running on your local network with WebSockets enabled
- A browser

---

## MQTT setup

Add this to your `mosquitto.conf` and restart:

```
listener 1884
protocol websockets
```

---

## Getting started

1. Open the page (GitHub Pages or just the HTML file locally)
2. Go to **Settings**, fill in your Tasmota IP and MQTT broker details, hit Save & Connect
3. Go to **Learn**, point your original remote at the blaster and capture some codes
4. Go to **Remote**, add a section, start adding buttons

That's it.

---

## Features

- **Learn** — puts the blaster in study mode, captures the raw IR code when you press a button on your original remote
- **Remote** — blank canvas, you add sections and buttons, buttons are shaped based on function (power, vol, nav, etc.)
- **Scenes** — chain multiple IR codes together with delays between them, good for input switching or power sequences
- **Devices** — all your saved codes in one place
- Connects via MQTT WebSocket or direct HTTP to Tasmota
- Everything saves to localStorage, nothing leaves your network

---

## Notes

- Each person who opens the page starts with their own blank remote — nothing is hardcoded
- If you're serving it over HTTPS (GitHub Pages) you'll need your MQTT broker on WSS, or just run it locally over HTTP
- Tested on Chrome/Firefox, works fine on mobile
