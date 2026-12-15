# Nintendo DS Lite → Game Boy Macro

A DIY hardware modification that transforms an original Nintendo DS Lite into a single-screen handheld console dedicated to playing Game Boy Advance games.

This project documents the process of converting an old Nintendo DS Lite into a Game Boy Macro, reusing its original motherboard, lower LCD, buttons and speaker.

One of the interesting aspects of this build is the use of a conventional, physically larger 330Ω resistor instead of the tiny SMD resistor normally used in this modification.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Final Result](#final-result)
- [Components and Tools](#components-and-tools)
- [The Conversion Process](#the-conversion-process)
  - [1. Disassembling the Nintendo DS Lite](#1-disassembling-the-nintendo-ds-lite)
  - [2. Removing the Upper Display](#2-removing-the-upper-display)
  - [3. Installing the Resistor](#3-installing-the-resistor)
  - [4. Speaker Installation and Wiring](#4-speaker-installation-and-wiring)
  - [5. Testing the Electronics](#5-testing-the-electronics)
  - [6. Final Assembly](#6-final-assembly)
- [My Modifications](#my-modifications)
- [Final Thoughts](#final-thoughts)
- [References](#references)

---

## Project Overview

The Game Boy Macro is a community-created modification that repurposes a Nintendo DS Lite into a single-screen handheld.

The DS Lite already supports Game Boy Advance cartridges through its GBA cartridge slot. By removing the upper display and modifying the motherboard, the console can operate using only its lower LCD.

The main challenge is that the DS Lite normally expects the upper display's backlight circuit to be present. A resistor must therefore be installed between two specific motherboard connections to allow the console to boot without the upper display.

This project follows the traditional Game Boy Macro conversion method, with a small variation in the physical installation of the resistor.

## Final Result

<!-- Replace with a photograph of your completed console -->

![Completed Game Boy Macro](images/final-build.jpg)

## Components and Tools

### Components

- Nintendo DS Lite (donor console)
- 330Ω resistor (conventional through-hole / axial type)
- Original Nintendo DS Lite speaker
- Electrical wire for speaker connections
- Insulation for exposed resistor leads and connections

### Tools

- Tri-wing screwdriver
- Small Phillips screwdriver
- Soldering iron
- Solder
- Tweezers
- Small wire cutters
- Prying tool or plastic spudger
- Hot glue gun or suitable adhesive

---

# The Conversion Process

## 1. Disassembling the Nintendo DS Lite

The first step is to carefully disassemble the original Nintendo DS Lite.

1. Remove the battery and battery cover.
2. Remove the screws securing the rear housing.
3. Carefully separate the rear housing from the console.
4. Disconnect the necessary ribbon cables and internal connections.
5. Carefully remove the motherboard from the housing.
6. Keep the lower LCD and its ribbon cable intact.

Take care when handling the ribbon cable connectors. Their locking mechanisms are fragile and can easily be damaged.

<!-- Photograph of the original DS Lite before disassembly -->
![Original Nintendo DS Lite](images/original-ds.jpg)

<!-- Photograph of the disassembled console -->
![DS Lite disassembly](images/disassembly.jpg)

## 2. Removing the Upper Display

The upper LCD assembly is no longer needed for the Game Boy Macro conversion.

Carefully disconnect and remove the upper display assembly while retaining the components needed for the conversion.

In particular:

- Keep the lower LCD connected and functional.
- Retain the original speaker, which can be reused.
- Keep the Wi-Fi/BIOS module connected, as it is required for the DS Lite to boot.

The motherboard should now be accessible for the electrical modifications.

<!-- Photograph of the exposed motherboard -->
![Exposed DS Lite motherboard](images/motherboard.jpg)

## 3. Installing the Resistor

This is one of the most important steps of the conversion.

The Nintendo DS Lite requires a 330Ω resistor between the motherboard pads labelled `LEDA2` and `LEDC2`.

This modification allows the motherboard to boot without the original upper display assembly.

### Standard method

Most Game Boy Macro tutorials recommend using a small 0805 SMD resistor (approximately 2.0 × 1.25 mm).

However, I did not have a resistor with sufficiently small physical dimensions available.

### My alternative installation

Instead of using an SMD resistor, I used a conventional, physically larger axial resistor with the required 330Ω resistance.

To make it fit inside the console:

1. I identified the `LEDA2` and `LEDC2` connections on the motherboard.
2. I prepared the resistor leads so they could reach the required solder points.
3. I bent the leads to create a suitable mounting arrangement.
4. I connected the resistor across `LEDA2` and `LEDC2`.
5. I used insulation on the relevant sections to prevent unwanted electrical contact.
6. I positioned the resistor along the motherboard, making use of the available internal space.

Although the resistor is considerably larger than the recommended SMD component, I managed to fit it inside the original housing by carefully arranging its position and leads.

The electrical resistance remains 330Ω; only the physical size of the component differs.

**Note:** The resistor must have the correct electrical value. Do not substitute a different resistance simply because the component fits better.

### Resistor installation photographs

<!-- Close-up showing the resistor and solder connections -->
![330 Ohm resistor installation](images/resistor-closeup.jpg)

<!-- Wider photograph showing how the resistor is positioned -->
![Resistor positioning on motherboard](images/resistor-positioning.jpg)

## 4. Speaker Installation and Wiring

Since the original speaker is located in the upper display assembly, it needs to be removed and relocated.

I reused the original DS Lite speaker and connected it to the motherboard using additional wires.

The motherboard provides dedicated speaker connections:

| Connection | Motherboard point |
|---|---|
| Right speaker signal | `SPR0` |
| Left speaker signal | `SPL0` |
| Speaker ground | Headphone jack ground |

For a single-speaker installation, use the appropriate speaker signal connection and ground.

### Installation process

1. Open the original upper display assembly.
2. Carefully remove the original speaker.
3. Prepare two wires of suitable length.
4. Solder the wires to the speaker terminals.
5. Connect the speaker signal wire to the appropriate motherboard pad.
6. Connect the ground wire to the appropriate ground point.
7. Route the wires along the motherboard.
8. Position the speaker inside the remaining console housing.

The speaker should be positioned so that it does not interfere with the motherboard, buttons or housing.

### Speaker installation photographs

<!-- Photograph showing the speaker connections -->
![Speaker wiring](images/speaker-installation.jpg)

<!-- Photograph showing the complete internal arrangement -->
![Internal layout before closing the console](images/internal-layout-before-closure.jpg)

## 5. Testing the Electronics

Before closing the console, it is important to verify that all modifications are working correctly.

Reconnect the necessary components and perform an initial test.

Check the following:

- The console powers on successfully.
- The lower LCD displays an image.
- The buttons respond correctly.
- The speaker produces sound.
- The console can load a Game Boy Advance cartridge.
- There are no loose wires or unintended electrical connections.

It is much easier to troubleshoot problems while the motherboard is still accessible.

## 6. Final Assembly

Once the electronics have been tested, the console can be prepared for final assembly.

1. Carefully arrange the internal wiring.
2. Make sure the resistor has sufficient clearance.
3. Ensure that no exposed leads can touch other motherboard components or the housing.
4. Secure the speaker in its final position.
5. Check that the buttons and other components are correctly positioned.
6. Carefully close the housing.
7. Reinstall the screws and battery.

Pay particular attention to the resistor, as its larger physical dimensions make component clearance more important than in a conventional SMD installation.

<!-- Photograph of the complete internal arrangement before closing -->
![Final internal assembly](images/internal-layout-before-closure.jpg)

## My Modifications

The main difference between my build and the standard Game Boy Macro tutorial is the resistor installation.

Instead of using the recommended small 0805 SMD resistor, I used a conventional 330Ω axial resistor.

Although it was physically larger, I adapted its leads and positioning to fit inside the original console.

This allowed me to complete the conversion without having to obtain a smaller resistor.

I also reused the original DS Lite speaker rather than purchasing a replacement.

These modifications demonstrate that the conversion can be completed using alternative components, provided the electrical requirements are respected and enough attention is given to internal component clearance.

## Final Thoughts

This project was a fun way to repurpose an old Nintendo DS Lite and give it a new purpose.

The conversion retains much of the original hardware while transforming the console into a dedicated Game Boy Advance handheld.

The resistor installation was the most interesting part of my build because I had to find an alternative to the small SMD component normally recommended in tutorials.

Overall, the project was a great introduction to console hardware modification, soldering and working with small electronic components.

---

## References

The following resources were useful references for understanding and completing the Game Boy Macro conversion:

1. [Game Boy Macro – DS Lite Macro Tutorial](https://gameboymacro.com/macro-tutorial-ds-lite/) – Original conversion guide, including resistor installation and speaker connections.
2. [Boxy Pixel – DS Lite Macro Assembly Guide](https://www.boxypixel.com/pages/assembly-guide-ds-lite-macro) – Additional assembly reference.
3. [The Broken Past – How to Make a Game Boy Macro from a DS Lite](https://www.youtube.com/watch?v=vM8WL5x7E6s) – Video tutorial covering the conversion process.

---

**Disclaimer:** This is an unofficial DIY hardware modification. Nintendo DS Lite disassembly, soldering and hardware modifications are performed at your own risk.
