---
title: "Giving the cloud a proper vocabulary"
date: 2019-06-10
summary: "Rewriting the MQTT side so the lamp speaks the same language as HomeKit, then teaching it to read the temperature and humidity of the room."
tags: ["project"]
status: "published"
period:
  from: 2019-06-05
  to: 2019-06-10
commits:
  from: "97bd8da"
  to: "48d54af"
  count: 3
reconstructed: true
generated: true
---

After the first chapter I had a lamp that worked, with a JSON document for its state, another for incoming messages, and a third for outgoing ones. Three documents to describe four numbers. It was time for a cleanup, and I did it in the most me way possible: by rewriting the whole thing.

Out went `nuvolaPayload`. In came four plain globals, `On`, `Hue`, `Brightness` and `Saturation`, and a callback that only touches what the message actually contains. It also converts units, because HomeKit thinks in degrees and percentages while the neopixel library wants numbers between 0 and 1:

```cpp

  deserializeJson(MQTTSubPayload, payload, length);

  if (MQTTSubPayload.containsKey("On")) {
    On = MQTTSubPayload["On"];
    if (On && !Brightness) {
      Brightness = 1;
    }
  }
  if (MQTTSubPayload.containsKey("Hue")) {
    Hue = MQTTSubPayload["Hue"];
    Hue /= 360;
  }
  if (MQTTSubPayload.containsKey("Brightness")) {
    Brightness = MQTTSubPayload["Brightness"];
    Brightness /= 100;
  }
  if (MQTTSubPayload.containsKey("Saturation")) {
    Saturation = MQTTSubPayload["Saturation"];
    Saturation /= 100;
  }

  activateStrip();
}

```

The little `if (On && !Brightness) Brightness = 1;` is a patch for a very real problem: if you say "turn on" to Siri and the stored brightness is zero, the lamp happily turns on to complete darkness. Great feature, zero light. I also made the reconnect delay ten times longer, probably because the lamp was knocking on the broker's door twice per second.

The topics were renamed too, and here the history shows me flip-flopping a bit. First the lamp talked on a topic with a "2" in its name, presumably a test setup that lived next to the real one, and then in the very next round I dropped the "2" and moved to the final names. Whatever "nuvola2" was, it only lived for a short while.

Then the sensor. A DHT11 went on pin D1, and every so often the lamp reads temperature and humidity, publishes them as JSON and goes back to being a lamp. The check for `isnan` is there because the sensor sometimes just says nothing, and the code has to be polite about it:

```cpp
    currentTEMPmillis = millis();

    if (currentTEMPmillis - startTEMPmillis > TEMPdelay) {

      DynamicJsonDocument MQTTPubSensorPayload(capacity);

      // Get temperature event and print its value.
      sensors_event_t event;
      dht.temperature().getEvent(&event);
      if (isnan(event.temperature)) {
        Serial.println("Error reading temperature!");
      }
      else {
        Serial.print("Temperature: ");
        Serial.print(event.temperature);
        Serial.println(" *C");
        MQTTPubSensorPayload["Temperature"] = event.temperature;
      }
      // Get humidity event and print its value.

```

The first version came from the Adafruit example, you can tell from the comments I left untouched. The reading interval is one minute, which is more than enough since room temperature isn't known for sudden plot twists.

One more detail: the button's long press was slightly broken after the rewrite, so a quick fix came along to make it behave again. The cloud now had a vocabulary, a thermometer and a button that mostly obeyed. It was starting to feel like an actual device, and not just a demo that I could hold together with a USB cable.
