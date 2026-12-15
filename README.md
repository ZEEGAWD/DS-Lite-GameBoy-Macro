# Nintendo DS Lite → Game Boy Macro with larger **330Ω resistor**

A DIY hardware modification that transforms an original Nintendo DS Lite into a single-screen handheld console dedicated to playing Game Boy Advance games.

This project showcases my conversion of an old Nintendo DS Lite, reusing its original motherboard, lower LCD, buttons and speaker.

One of the interesting aspects of this build is the use of a conventional, physically larger **330Ω resistor** instead of the tiny SMD resistor normally used in this modification.

This repository is intended to showcase what I did and demonstrate that the conversion is possible using a larger resistor. It is not a detailed, step-by-step walkthrough.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Final Result](#final-result)
- [Components and Tools](#components-and-tools)
- [The Conversion](#the-conversion)
  - [Resistor Modification](#resistor-modification--the-main-difference)
  - [Speaker Installation](#speaker-installation)
  - [Testing and Assembly](#testing-and-assembly)
- [My Modifications](#my-modifications)
- [Step-by-Step Guide and References](#step-by-step-guide-and-references)
- [Final Thoughts](#final-thoughts)

---

## Project Overview

The Game Boy Macro is a community-created modification that repurposes a Nintendo DS Lite into a single-screen handheld.

The DS Lite already supports Game Boy Advance cartridges through its GBA cartridge slot. By removing the upper display and modifying the motherboard, the console can operate using only its lower LCD.

The upper display's backlight circuit normally needs to be accounted for when performing this conversion. A **330Ω resistor** is installed between the motherboard connections labelled `LEDA2` and `LEDC2`, allowing the console to boot without the original upper display assembly.

## Final Result

Here is a video of my completed Game Boy Macro:

https://github.com/user-attachments/assets/0fdc87b3-1d93-47b7-b5e9-965b0bcc3e71

---

## Components and Tools

### Components

- Nintendo DS Lite (donor console)
- 330Ω conventional through-hole / axial resistor
- Original Nintendo DS Lite speaker
- Electrical wire for speaker connections
- Insulation for exposed resistor leads and connections

### Tools

- Tri-wing screwdriver
- Small Phillips screwdriver
- Soldering iron and solder
- Tweezers
- Small wire cutters
- Plastic prying tool or spudger
- Hot glue gun or suitable adhesive

---

## The Conversion

The conversion involves disassembling the original DS Lite, removing the upper display assembly, modifying the motherboard and relocating the original speaker.

The lower LCD, motherboard and buttons are retained, allowing the console to function as a dedicated Game Boy Advance handheld.

### Resistor Modification – The Main Difference

Most Game Boy Macro conversion guides recommend a small **0805 SMD resistor**, measuring approximately 2.0 × 1.25 mm.

I did not have a resistor with sufficiently small physical dimensions available, so I used a conventional, physically larger **330Ω axial resistor** instead.

To make it fit inside the console, I:

1. Identified the `LEDA2` and `LEDC2` connections on the motherboard.
2. Prepared and bent the resistor leads to reach the required solder points.
3. Soldered the resistor across the two connections.
4. Insulated the relevant exposed sections to prevent unwanted electrical contact.
5. Carefully positioned the resistor along the motherboard to make use of the available internal space.

Although the resistor was considerably larger than the recommended SMD component, I managed to accommodate it inside the original housing.

**The electrical resistance remains 330Ω. Only the physical size and package type are different.**

![Motherboard](images/motherboard.jpg)

![330Ω resistor installation](images/resistor-closeup.jpg)


### Speaker Installation

I reused the original DS Lite speaker instead of purchasing a replacement.

Since the speaker is originally located in the upper display assembly, it had to be removed and relocated. I used additional wires to reconnect it to the motherboard and positioned it inside the remaining housing.

![Speaker installation and wiring](images/speaker-installation.jpg)

### Testing and Assembly

After completing the modifications, I checked that:

- The console powered on successfully.
- The lower LCD displayed an image.
- The buttons responded correctly.
- The speaker produced sound.
- The console could load a Game Boy Advance cartridge.
- The larger resistor and wiring fitted inside the housing without unwanted electrical contact.

---

## My Modifications

The main difference between my build and the conventional Game Boy Macro conversion is the resistor installation.

Instead of using the recommended small 0805 SMD resistor, I used a physically larger conventional 330Ω axial resistor. By adapting its leads and carefully arranging its position, I managed to fit it inside the original DS Lite housing.

I also reused the original DS Lite speaker.

This build demonstrates that the conversion is still possible when the smaller SMD resistor is not available, provided that the correct electrical resistance is used and sufficient attention is given to component clearance and insulation.

---

## Step-by-Step Guide and References

This repository is intended to showcase my own build rather than replace a complete conversion tutorial.

For anyone interested in performing the modification, I recommend following a dedicated step-by-step guide:

**YouTube video tutorial:**

[The Broken Past – How to Make a Game Boy Macro from a DS Lite](https://www.youtube.com/watch?v=vM8WL5x7E6s)

Additional references:

1. [Game Boy Macro – DS Lite Macro Tutorial](https://gameboymacro.com/macro-tutorial-ds-lite/) – Original conversion guide, including resistor installation and speaker connections.
2. [Boxy Pixel – DS Lite Macro Assembly Guide](https://www.boxypixel.com/pages/assembly-guide-ds-lite-macro) – Additional assembly reference.

---

## Final Thoughts

This project was a fun way to repurpose an old Nintendo DS Lite and give it a new purpose.

The most interesting part of my build was finding an alternative to the tiny SMD resistor normally used in the conversion. Using a physically larger 330Ω resistor required some extra care with positioning, but it allowed me to complete the modification with the components I had available.

Overall, it was a great hands-on project involving console hardware modification, soldering and working with small electronic components.

---

**Disclaimer:** This is an unofficial DIY hardware modification. Nintendo DS Lite disassembly, soldering and hardware modifications are performed at your own risk.
