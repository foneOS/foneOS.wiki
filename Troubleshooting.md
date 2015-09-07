This document contains information on common errors encountered when setting up foneOS.

### I see a zig-zag pattern of 4 red squares!
![Zigzag pattern](https://cloud.githubusercontent.com/assets/1904587/9723358/7d26164a-558d-11e5-9df5-6fb575429111.png)

If you see a screen like the one picture above, it mean foneOS could not load its assets. Make sure you've [[set them up correctly|Setting up foneOS assets]]. foneOS requires these files to function. If you are sure that everything is in the right place, you should check to make sure the Lato font files are not corrupted. If you are sure there is no corruption, there may be an issue with the FreeType library on your device.

### I get a compilation error when I try to build a non-simulator build!
Make sure you have configured your devices correctly in `HardwareManager.cpp`. The `HardwareManager::Init()` function is what foneOS uses to determine the hardware of your device. If it is configured incorrectly, you may get compile errors or weird behavior. Note that you might have to write a driver if your hardware is not already supported by foneOS.

### I've built on a real device, but the carrier is listed as "Fake Carrier"!
Please see the above issue. ("I get a compilation error when I try to build a non-simulator build!")

### When I try to compile, I get an "Unknown (display/touch input/modem)" error!
Please see the above issue. ("I get a compilation error when I try to build a non-simulator build!")

If you have an error not on this list, please [make a new issue](https://github.com/thatoddmailbox/foneOS/issues/new).