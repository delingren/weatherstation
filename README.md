# Weather Station

## Goals of this challenge:

* Pull current weather data and forecast from openweathermap
* Display forecast on a screen
* Show current temperature like an analog thermometer with a needle (see picture below)
* Sync date and time with a time server

![analog thermometer](./analog_thermometer.jpeg)

## Microcontroller

We will be using a [ESP32-C3 Super Mini Plus](https://www.nologo.tech/en/product/esp32/esp32c3SuperMini/esp32C3SuperMini.html#dimension-diagram) dev board, since we need to be able to connect to the Internet for getting the real time and weather.

This particular board comes with these accessories:

* On-board LED (pin 8)
* On-board Neopixel (also pin 8, reused)
* External WiFi antenna connector

In Arduino IDE, you'll need to install the board manager for ESP32 family microcontrollers. There are plenty of tutorials online. E.g. this [official doc](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html).

Then choose *Nologo ESP32C3 Super Mini* as your board. Note: if Arduino IDE fails to upload a sketch, as it happens sometimes, try unplugging the USB cable, pressing and holding BOOT button, and plugging the cable again before releasing the button.

The following picture is the pinout of this particular dev board. Note that this is the bottom view. Don’t forget to flip the image when looking at the top.

## Servos

Now you will learn what servos are and how to control them! There are so many great tutorials online. So I'm not going to repeat them. Here's a couple of articles from one of my favorite sites on microcontrollers:

* https://dronebotworkshop.com/servo-motors-with-arduino/
* https://dronebotworkshop.com/esp32-servo/

The former is about servos in general and the latter is specific to esp32 microcontrollers.

You will be using a servo to control the needle of the analog thermostat. Note that a servo moves only 180 degrees. So we will only use a half-circle for the dial. We need to map the position (0-180 degrees) to the temperature (-15 to 45 Celsius should be good for Seattle).

And here are the steps you need to take for this challenge:

* Install ESP32Servo library
* Load up example `Sweep` in Arduino IDE (the example is available after installing ESP32Servo library)
* Read the comments for pin assignment and make changes if needed. Noted that we only need to allocate one timer, which is enough for up to 4 servos.

Typically, servos rotate 180 degrees, and the pulse width range is either 1000-2000 μs or 500-2500 μs. Nominally, the [servos](https://www.amazon.com/dp/B098P7TLJ9) we use are 500-2500 μs. But due to inaccuracy of either the servos or the frequency of the microcontroller, I found that 570-2500 works fine and it gives you slightly more than 180 degrees. It also varies from one servo to another. So you may need to calibrate the range slightly for each servo. The way to do is basically trial and error, using the sweep example.

## Display:

Driving an SPI display with an ESP32 is not very different from an Arduino Leonardo that you have done before. You just need to adjust the wiring as follows, for ESP32-C3.

|TFT |ESP32|
|----|--|
|SCL |4 |
|SDA |6 |
|RES |7 |
|DC  |10|
|CS  |9 |

Pins 4 and 6 are the hardware SPI, thus cannot be changed unless you want to remap them or use software SPI. For the other three pins, you should be able to use any pins. Hint: avoid pin 8, so that you could use the build-in LED or NeoPixel later for other purposes, such as an error indicator.

You can use your previous exercise to verify the wiring. Now, you need to work with a designer (wink, wink) to decide how you want to display the weather forecast on the screen. You also want to go back to this [tutorial](https://learn.adafruit.com/adafruit-gfx-graphics-library/graphics-primitives) and learn how to draw lines and shapes. If you want to get fancy, you can also create bitmap icons for weather conditions and use `drawBitmap` to display them.

## WiFi

First, make sure WiFi works by loading the example `WiFi Client Basic`, which comes with the ESP32 board manager you installed previously, changing the code for your WiFi, and monitoring the Serial Monitor. As long as you can get an IP address, you should be good, and don't worry about the rest of the example. Note that ESP32 only supports 2.4 GHz, not 5 GHz

## Get Weather online
Library: OpenWeather by Bodmer

TBD

### Documentation:

* Getting current weather: https://openweathermap.org/current
* Getting 5-day forecast: https://openweathermap.org/forecast5
* Weather condition codes (obviously, the icons are useless to us): https://openweathermap.org/weather-conditions

## Get Real Time

As an bonus, let's also add date to the forecast! To do that, we need to know the current date when we boot up and occasionally calibrate it, as the clock of the microcontroller tends to drift off over a long period of time.

Here is a [great tutorial](https://www.makerguides.com/how-to-synchronize-esp32-clock-with-sntp-server/) on this topic. You can even make a standalone project if you're interested!

You want to get the time when the code starts to run. Then, you want to update it periodically. For a toy project like this, once a day is probably sufficient.

## Integration

After coding up and verifying your code, and making sure the servo is working as intended, we can make a nice looking enclosure and put everything inside!

TBD