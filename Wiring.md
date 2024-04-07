# Wiring

Wiring for the 3DChameleon is simple. All you need is two female-to-female dupont cables.

**Steps:**
1. Unplug the limit switch from the 3DChameleon, taking note of which color wire was plugged into where.
2. Plug one dupont into the 3DChameleon, where the black wire of the limit switch used to be. To avoid confusion, use a black dupont here if possible.
3. Plug another dupont into the 3DChameleon, where the green wire of the limit switch used to be.
4. Connect the black dupont to a GND pin of your Raspberry Pi; see [pinout.xyz](https://pinout.xyz/) for where this pin is.
5. Connect the other dupont to a GPIO pin of your Raspberry Pi. The default config uses GPIO18, but you can use any other pin as long as it starts with "GPIO".