Welcome to the MIDI-Keyboard wiki!

This code is for wiring an old keyboard to a Raspberry Pi zero W which acts as a USB MIDI device on any windows PC.

It's important to note that setting up the Pi Zero as a MIDI device uses up the usb port, so you can longer use the usb to ssh in. Before you start on the Pi setup the Pi to your wifi network, I used this guide for rasbian stretch lite:

https://www.losant.com/blog/getting-started-with-the-raspberry-pi-zero-w-without-a-monitor

To setup the Pi zero follow this guide 
https://ixdlab.itu.dk/wp-content/uploads/sites/17/2017/10/Setting-Up-Raspberry-Pi-for-MIDI.pdf

If you want to use leds with your keyboard, install the neopixel libraries:

TODO ADD LINK.....

install mido and python-rtmidi as sudo instead of regular user as the neopixel lib needs to be sudo

The python code just needs to be ran on startup using rc.local or service