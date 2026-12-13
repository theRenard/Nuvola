---
title: "Listening for a sleeping child, and putting it all on a shelf"
date: 2020-02-01
summary: "A sound sensor wired into a small state machine, a pile of library IDs, and finally a README with the only pictures this project will ever have."
tags: ["project"]
status: "draft"
period:
  from: 2019-06-18
  to: 2020-02-01
commits:
  from: "42d8b9e"
  to: "3854acf"
  count: 4
reconstructed: true
generated: true
cover: "assets/nuvola-cloud-lamp-glowing.jpeg"
---

The last sensor was a sound detector. It's a tiny board with a microphone and a blue trimmer that I get to turn with a screwdriver, and it outputs a digital signal, so the lamp can tell whether the room is noisy, but not what the noise is. Honest limits.

A raw digital pin flickers a lot, though, so I did not want to publish every blip. My answer was a finite state machine library and a small diagram I drew in my head and then typed:

```cpp
    fsm.add_transition(&initialState, &waitState, SOUND, NULL);
    fsm.add_timed_transition(&waitState, &soundDetectedState, 10000, NULL);
    fsm.add_transition(&soundDetectedState, &motionDetectedState, SOUND, NULL);
    fsm.add_timed_transition(&soundDetectedState, &initialState, 5000, NULL);
    fsm.add_transition(&motionDetectedState, &motionDetectedState, SOUND, NULL);
    fsm.add_timed_transition(&motionDetectedState, &finalState, 5000, NULL);
    fsm.add_transition(&finalState, &motionDetectedState, SOUND, NULL);
    fsm.add_timed_transition(&finalState, &initialState, 5000, NULL);

```

Reading it back, the idea seems to be: a first sound only wakes the machine up, a second one after a pause means something is really happening, and the "motion detected" state keeps itself alive as long as noise keeps coming. When the noise stops, it cools down and resets, and sends a "not detected" message on the way out. The sensor is published as a motion sensor, because that was probably the nearest thing HomeKit understands. The loop that feeds it is almost embarrassingly short:

```cpp
  soundDetectedVal = digitalRead(soundDetectorSensor);

  if (soundDetectedVal == 0) fsm.trigger(SOUND);

  fsm.run_machine();

```

One save in this stretch is labelled just "update", and it touched a couple dozen files while changing zero lines of code. It looks like my editor's cache of parsed headers sneaking into the project, which I should have kept out. Even the vague saves teach something.

After that, the only thing I touched was the library list. Instead of trusting whatever was installed on my machine, the project now names its dependencies by their registry numbers, which is great for reproducibility and terrible for readability: `18`, `31`, `664`. I can't tell you which is which without looking each up, and that is the price of finally making it build elsewhere.

Finally the README. It says, with a shrug, that this is a very personal project with no documentation but two pictures. I counted three. The lamp is a cloud-shaped fabric shade with the controller board sitting under it, glowing a soft purple:

![The cloud-shaped lamp glowing purple, with the controller board and its sensors lying on a cutting mat below](assets/nuvola-cloud-lamp-glowing.jpeg)

The brain is a small ESP8266 board plugged into a ready-made board I had from another project, because I only needed three GPIO pins. The sound sensor sits at the top, the DHT11 in the middle:

![Top view of the controller board with the ESP8266 module, the blue DHT11 humidity sensor and the sound detector wired with red, black and yellow cables](assets/nuvola-circuit-board.jpeg)

And on the other end, there's the proof that it really talks to the house: the tiles in the Home app for the lamp, the humidity, the temperature and the sound sensor that was triggered, which looks like it was caught in the act:

![A phone screenshot of the Home app with four tiles named Nuvola for the light, humidity, sound sensor and temperature, over a sunset rooftop view](assets/nuvola-homekit-tiles.jpeg)

A Node-RED server and homebridge do the translation to Siri. They don't live in this repo, so as far as the project is concerned, they're a mystery I'll leave to a future me.
