# 3dchameleon.cfg

# New Version
Run in your terminal:
```
cd ~/3dchameleon-klipper
./update.sh
```
This will create `3dchameleon.cfg` in `~/printer_data/config`. Make sure that `[include 3dchameleon.cfg]` is in your `printer.cfg`. If not, add it (or run `./install.sh`) to do it automatically.
See [Configuration](https://github.com/3DCoded/3dchameleon-klipper/wiki/Configuration) to see all the options you can set for the `[3dchameleon]` config section. After that, change the `pin` of the `[output_pin 3dchameleon]` to reflect the same pin that the Chameleon relay is connected to. If it is connected to a GPIO pin on the klipper host, see [this](https://www.klipper3d.org/RPi_microcontroller.html) for setting up a Linux MCU.

### Deprecated 
In the same folder as your `printer.cfg`, you will need to create a new file named `3dchameleon.cfg`. In it, you can copy and paste the contents of [3dchameleon.cfg](https://github.com/3DCoded/3dchameleon-klipper/blob/main/3dchameleon.cfg). After that, add `[include 3dchameleon.cfg]` to your `printer.cfg`.