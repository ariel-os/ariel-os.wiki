# Learning Network Stack Development on Ariel OS

## Intro

As a part of my Master's thesis, I am currently acquiring sufficient knowledge for implementing additional network layers on Ariel OS. The goal is to eventually provide an asynchronous no_std variant of an MQTT client over TLS.
In order to document my onboarding process, I am writing this blog which will contain some details of every step on my journey. I hope this information will also prove useful for future Ariel newbies like me.

## Hardware

For testing I am using a Nordic nRF52840dk development kit. This single-board computer comes with several peripherals like a 2.4 GHz antenna, multiple programmable LEDs, an on-board USB debugging probe and more. Since Ariel OS fully supports it, this will be my main development hardware.

## Example Program for LED Manipulation via Telnet

As my first programming task, I was instructed to write some code that is able to toggle an LED when receiving the command over TCP via telnet.

Luckily, there were already some fitting examples which I could use as a starting point:

1. "tcp-echo" - launches a TCP service that acts as a input-output loopback
2. "blinky" - toggles the LED on and off according to a set duration
