# Introduction #

Here you find instructions to get avr-netino working.
Avr-Netino is a port of the [arduino](http://arduino.cc) _avr_ software to
program the
AVR-Net-IO board (Art.Nr. 810 058 or 810 073) from [Pollin](http://www.pollin.de/) with the arduino ide. The hardware of the optional Add-on for AVR-Net-IO (Art.Nr. 810 112) is supported by additional libraries.

# Contents #
  * What you need
  * Installation
  * Burning bootloader
  * Running sketches

# What you need #
  * An AVR-Net-IO board with ATmega32/ATmega644(p) and _auto reset_ feature.
    See [[Add Auto Reset]] for   instructions to add this to your board.
  * An AVR isp programmer, or an other arduino board
  * The Arduino software version 0022 or later.
  * The Source code file [(zip or tar.gz)](https://github.com/cniweb/avr-netino/releases)
  * Optional: Add-on for AVR-Net-IO

# Installation #
  1. Install arduino software.
  1. Unpack the avr-netino-`*`.zip file in the arduino installation directory. This will add avrnetio under hardware and patch SD lib in libraries. Libraries for the Add-on hardware are installed too.
  1. If you install from the mercurial repository, you have to compile the bootloader and to create the boards.txt file in hardware/avrnetio/.

# Burning bootloader #
  1. Connect your board with your isp programmer
  1. Start arduino ide
  1. Select avrnetio w/ _your ATmega_ from **Tools->Board**
  1. Select **Tools->Programmer->_your programmer_**
  1. Select **Tools->Burn Bootloader**

# Running sketches #
  1. Connect your board via RS232 (a USB to RS232 cable will be ok)
  1. Start arduino ide
  1. Write a sketch or load an example - look at [[What You Get]] for differences to arduino boards
  1. Select avrnetio w/ _your ATmega_ from **Tools->Board**
  1. Hit upload button

> Have fun.