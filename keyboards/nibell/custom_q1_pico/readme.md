# Custom Q1 Pico

![Custom Q1 Pico](https://i.imgur.com/IMGUR_LINK_HERE.jpg)

A through-hole drop-in replacement PCB for the Keychron Q1 V2 (ISO, knob) case, driven by a Raspberry Pi Pico.
It reuses the stock case, plate, stabilizers, encoder and USB-C/Mac-Win daughterboard.

* Keyboard Maintainer: [nibell](https://github.com/Nibell)
* Hardware Supported: Custom Q1 Pico PCB, Raspberry Pi Pico (RP2040)
* Hardware Availability: [GitHub](https://github.com/Nibell/Keyboards/tree/main/custom-q1-pico)

Make example for this keyboard (after setting up your build environment):

    make nibell/custom_q1_pico:vial

Flashing example for this keyboard:

    make nibell/custom_q1_pico:vial:flash

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Bootloader

Enter the bootloader in 3 ways:

* **Bootmagic reset**: Hold down the top left key (Esc) and plug in the keyboard
* **Physical reset button**: Double-tap the RESET button on the PCB, or hold BOOT and tap RESET
* **Keycode in layout**: Press the key mapped to `QK_BOOT` if it is available

## Mac/Win switch

The stock Mac/Win slide switch selects the default layer: layers 0/1 for Mac, 2/3 for Windows.
