Welcome to the MIDI-Keyboard wiki!

This code is for wiring an old keyboard to a Raspberry Pi zero W which acts as a USB MIDI device on any windows PC.

To setup the Pi zero follow this guide 
https://ixdlab.itu.dk/wp-content/uploads/sites/17/2017/10/Setting-Up-Raspberry-Pi-for-MIDI.pdf

install mido and python-rtmidi as sudo instead of regular user as the neopixel lib needs to be sudo

The python code just needs to be ran on startup using rc.local or service