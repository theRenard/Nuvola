---
title: "A cloud that learns to blink"
date: 2019-05-31
summary: "The first nights with an ESP8266, ten neopixels and a single button: lights on, lights off, and a long press that did more than I planned."
tags: ["project"]
status: "draft"
period:
  from: 2019-05-27
  to: 2019-05-31
commits:
  from: "e781a96"
  to: "32c8551"
  count: 11
reconstructed: true
generated: true
---

The plan was simple, and very personal: a lamp for my daughter that talks to the rest of the house. Day one of the repo was the usual ritual, an empty PlatformIO project for an ESP8266 board, a CI file that I probably never looked at again, and a folder of README stubs that I also never touched. Very professional.

The first real thing that worked was ten neopixels. I started from the stock example of the NeoPixelBus library, the one that cycles red, green, blue and white, and kept the example's comment about "this example assumes 4 pixels" even though I had ten. The comment is still lying in the code, and I still can't be bothered to fix it.

Then came the button. One physical button had to do everything, so I pulled in a switch library and started teaching it tricks: a click toggles the lamp, a long press lights the pixels up two at a time, like a little progress bar for a night light. It seems the long press was the fun part, because it got its own saved step and a fix later on.

That long-press loop is basically a tiny state machine written with `millis()` and good intentions:

```cpp
  if (currentLongPressMillis - startLongPressMillis >= longPressDelay && pushed) {


    if (longPressActivePixels <= PixelCount) {

      longPressActivePixels += 2;

      nuvolaPayload["On"] = true;
      nuvolaPayload["Brightness"] = 1;
      nuvolaPayload["Hue"] = 1;
      nuvolaPayload["Saturation"] = 1;

    } else {

      longPressActivePixels = 0;

      nuvolaPayload["On"] = false;
      nuvolaPayload["Brightness"] = 0;
      nuvolaPayload["Hue"] = 0;
      nuvolaPayload["Saturation"] = 0;

    }

```

Notice how the lamp's state lives in a JSON document, `nuvolaPayload`, with On, Brightness, Hue and Saturation. I chose that shape on purpose: it's what Siri's idea of a light bulb looks like, so the MQTT messages could carry it later without any translation. At least that is how I would like to remember it. The comment at the top of the file, a payload with those four fields, was written before the code that used it, so I guess I did have a plan.

And the strip itself just takes those four values and paints the first N pixels, the rest go black:

```cpp

  for (int i = 0; i <= PixelCount; i++) {
    const HsbColor color = (i < activePixels) ? hsbColor : hsbBlack;
    strip.SetPixelColor(i, color);
  }

  strip.Show();
}

void sendNuvolaStatusOverMQTT() {

```

After the button, MQTT showed up: a WiFi manager, a PubSubClient and ArduinoJson all joined in one go. I got the lamp to subscribe to a topic and flip its lights from a message, and then immediately had to fix the subscribe, and then fix the publish. Two fixes in a row, with labels as descriptive as "pub". The bug was that I deserialized incoming messages straight on top of the lamp's own state, so a message missing a field wiped it out. The cure was a second, separate document for incoming messages, copied field by field into the real one.

So the chapter ends with a cloud that can blink, be dimmed by hand, and listen to a broker. It is also a cloud with a lot of copy-pasted `nuvolaPayload["Hue"] = 0;` lines. Foreshadowing.
