# Introduction

Minimalistic messenger application for Arduino, using morse code - 'cause nothing is simpler than pressing one giant button.

## Required libraries
The following libraries can be downloaded and installed in the Arduino IDE library manager.
* [Arduino_JSON](https://github.com/arduino-libraries/Arduino_JSON)
* [PubSubClient (Arduino Client for MQTT)](https://pubsubclient.knolleary.net/)

A manual installation is required for:
* [arduino-tm1637](https://github.com/bremme/arduino-tm1637)

## Hardware
Required are the following modules:
* Adafruit Feather HUZZAH ESP8266
* Particle Grove Shield
* Grove 4-Digit Display (TM1637): Connect to `D2` on the Particle Grove shield
* Grove Button: Connect to `D4` on the Particle Grove shield

# Running the code
## Morse client
The Arduino works as a combined morse code sender and receiver.
1. Open `morse_arduino\morse_arduino.ino` and change the char arrays `password` and `ssid` to match the credentials of your WiFi.
1. Make sure the required libraries are installed.
1. Connect _only_ the display
1. Upload the program to the ESP8266
1. The display shows "INIT"
1. After the "INIT" disappears, connect the button to the aforementioned pins.

## Glue code
Can be run on any NodeJS machine, e.g. on a Raspberry PI, but also locally on any Windows, Linux or OSX machine.
1. `cd morse_node`
1. Download node modules with `yarn` or `npm install`.
1. Start the MQTT client with `yarn start` or `npm start`.

### Use own IFTTT account
1. Generate a new key for your IFTTT webhook.
1. Open [morse_node\index.js](morse_node\index.js) and change `ifttt_key` to your new key.
1. Create your own applets in the IFTTT web interface.


## Web client
A very simple web client is provided and can be used to interact with the devices.
__The web client has only been tested in Firefox and Chrome__.

The web client is not required and entirely optional. `index.html` can be opened directly. An online version is hosted on GitHub pages: [https://fhnw-iot-4ia.github.io/iot-project-the_last_ones/](https://fhnw-iot-4ia.github.io/iot-project-the_last_ones/).

# Sources
* [ThingSpeak MQTT](https://ch.mathworks.com/help/thingspeak/mqtt-api.html)
* [IFTTT webhooks](https://ifttt.com/maker_webhooks)
* [Morse code tree](https://upload.wikimedia.org/wikipedia/commons/c/ca/Morse_code_tree3.png)
* [Particle Grove pins](https://github.com/tamberg/fhnw-iot/wiki/Grove-Adapters#mapping)