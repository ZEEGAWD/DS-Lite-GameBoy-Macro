# DS-Lite-GameBoy-Macro
A DIY conversion of a Nintendo DS Lite into a Game Boy Macro.
# Nintendo DS Lite → Game Boy Macro

A DIY hardware project converting an old Nintendo DS Lite into a single-screen handheld console inspired by the original Game Boy Advance.

The project reuses the original Nintendo DS Lite motherboard, lower LCD, buttons and internal components to create a device dedicated to playing Game Boy Advance games.

## Project Overview

The Game Boy Macro is a community-created modification that transforms a Nintendo DS Lite into a single-screen handheld.

Instead of using both displays, the upper display is removed and the lower display becomes the only screen. Some hardware modifications are necessary to allow the console to boot without detecting the original upper display.

### Final Result

<!-- Add your best photograph of the completed console here -->

![Completed Game Boy Macro](images/final-build.jpg)

## Hardware and Components

- Nintendo DS Lite (donor console)
- 330Ω resistor (larger physical package used in this build)
- Original Nintendo DS Lite speaker(s)
- Electrical wires
- Solder and soldering iron
- Phillips screwdriver
- Tri-wing screwdriver
- Tweezers
- Hot glue or suitable adhesive
- Tools for modifying the plastic housing

## Conversion Process

### 1. Disassembling the Nintendo DS Lite

The first step was to disassemble the original Nintendo DS Lite.

- Remove the battery and battery cover.
- Remove the screws securing the rear housing.
- Carefully separate the two halves of the housing.
- Disconnect the necessary ribbon cables and internal connections.
- Remove the motherboard from the housing.
- Disconnect and remove the upper LCD assembly.

The lower LCD, motherboard and necessary internal components must be preserved.

**Important:** The Wi-Fi/BIOS module must remain connected for the console to boot.

<!-- Add photograph of the disassembled DS -->
![DS Lite disassembly](images/disassembly.jpg)

### 2. Installing the Resistor

One of the most important parts of the conversion is making the DS Lite boot without its upper LCD.

The original modification uses a 330Ω resistor connected between the motherboard pads labelled `LEDA2` and `LEDC2`.

This modification simulates the electrical condition expected from the upper display and allows the console to operate with only the lower screen.

**My modification:**

I did not have a small surface-mount resistor suitable for the available space. Instead, I used a physically larger resistor with the required resistance.

Although the component was larger than the recommended one, I managed to fit it inside the console by carefully positioning and squeezing it into the available space.

The electrical resistance was selected for the modification; the difference was its physical size, not its resistance value.

<!-- Add photograph showing the resistor and its position -->
![Resistor installation](images/resistor-installation.jpg)

<!-- Add a close-up photograph of the resistor -->
![Resistor close-up](images/resistor-closeup.jpg)

### 3. Speaker Installation

Since the original upper display assembly also contains the speakers, audio needs to be retained after removing it.

The speaker can be salvaged from the original upper assembly and connected directly to the motherboard.

The typical DS Lite speaker connections are:

- Right speaker signal: `SPR0`
- Left speaker signal: `SPL0`
- Speaker ground: `VGND` or an appropriate motherboard ground point.

Speaker wiring should be checked against the motherboard revision and the actual solder points before installation.

<!-- Add photograph of speaker wiring -->
![Speaker installation](images/speaker-installation.jpg)

### 4. Testing the Electronics

Before permanently assembling the console, test the modification.

Check that:

- The console powers on successfully.
- The lower LCD displays an image.
- The buttons respond correctly.
- The speaker produces sound.
- The console can load a Game Boy Advance game.

It is much easier to troubleshoot electrical problems before completing the housing.

### 5. Housing Modification and Assembly

With the electronic modifications completed, the console can be assembled into its final single-screen configuration.

- Prepare the housing for the removal of the upper display.
- Make the necessary adjustments to the plastic housing to accommodate the remaining components.
- Secure the speaker and resistor.
- Ensure that wires do not interfere with the buttons or other moving parts.
- Reassemble the console and check that everything fits properly.

<!-- Add photographs of the housing modifications -->
![Housing modification](images/shell-modification.jpg)

### 6. Final Result

The conversion is complete!

An old Nintendo DS Lite has been repurposed into a Game Boy Macro, retaining its original hardware while providing a dedicated Game Boy Advance gaming experience.

<!-- Add final front and rear photographs -->
![Finished console](images/final-build.jpg)

![Back of the console](images/finished-console-back.jpg)

## Notes and Lessons Learned

- A physically larger resistor can be used instead of the recommended small SMD package, provided the electrical value and connections are correct.
- Component clearance is important when reassembling the housing.
- Test the electronics before permanently securing everything.
- Handle the ribbon cable connectors carefully, as they are fragile.

## References

The following guides were useful references for understanding the conversion:

- [Game Boy Macro – DS Lite Macro Tutorial](https://gameboymacro.com/macro-tutorial-ds-lite/)
- [Boxy Pixel – DS Lite Macro Assembly Guide](https://www.boxypixel.com/pages/assembly-guide-ds-lite-macro)
- [The Broken Past – How to Make a Game Boy Macro](https://www.youtube.com/watch?v=vM8WL5x7E6s)

---

**Disclaimer:** This is an unofficial DIY hardware modification. Perform soldering and disassembly at your own risk.
