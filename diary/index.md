---
title: "Nuvola"
summary: "A cloud-shaped lamp for my daughter, built on an ESP8266 that talks MQTT: ten neopixels, a button, and temperature, humidity and sound sensors, all reachable from HomeKit."
status: "paused"
started: 2019-05-27
stack: ["C++", "PlatformIO", "ESP8266", "MQTT", "NeoPixel", "Node-RED", "homebridge"]
cover: "assets/nuvola-cloud-lamp-glowing.jpeg"
---

A very personal project: a lamp that publishes its state and its sensor readings over MQTT, while a Node-RED and homebridge setup turns those messages into Siri actions and back.
