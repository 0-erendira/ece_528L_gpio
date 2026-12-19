# ECE 528/L - Robotics and Embedded Systems Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## GPIO Lab
The GPIO lab interfaces with the following:

* User buttons and LEDs of the TI MSP432 LaunchPad
* PMOD SWT (4 Slide Switches) - [Product Link](https://digilent.com/reference/pmod/pmodswt/start)
* PMOD 8LD (8 LEDs) - [Product Link](https://digilent.com/shop/pmod-8ld-eight-high-brightness-leds/)

# ECE 528/L Lab 0 — GPIO

## Overview

This lab uses C and the MSP432 LaunchPad's memory-mapped GPIO registers to read the onboard buttons and the PMOD SWT switches and to drive the onboard LEDs and the eight LEDs on the PMOD 8LD. The switch settings select which LED pattern runs.

## Analysis and Results

The onboard buttons are active low, so a press reads as a logic 0. The following outputs are expected for the lab's button and switch tests.

| Input | Expected result |
| --- | --- |
| Button 1 only, in the button-controlled mode | LED1 and the even-numbered PMOD LEDs light up. The RGB LED is off. |
| Button 2 only, in the button-controlled mode | The RGB LED is blue, the odd-numbered PMOD LEDs light up, and LED1 is off. |
| Both buttons, in the button-controlled mode | LED1 and the green RGB channel toggle every second. All PMOD LEDs are off. |
| Neither button, in the button-controlled mode | All eight PMOD LEDs are on and the onboard LEDs are off. |
| SWT2 only | The PMOD LEDs display a binary countdown from 255 to 0 at 100 ms per count. LED1 is on and the RGB LED is blue. |
| SWT3 or SWT4 alone | A single lit LED moves across the PMOD LEDs at 200 ms per step. SWT3 shifts left and SWT4 shifts right. |
| SWT0 and SWT1 only | The Johnson counter fills the PMOD LEDs one bit at a time and then clears them one bit at a time. It repeats after 16 states at 200 ms per step. |

## Author Contributions

Jose Flores and Erendira Miranda worked together on this lab.
