# Slicer Setup
### This guide will explain how to setup PrusaSlicer with your plugin, optomizing some settings for this plugin.
1. In PrusaSlicer, go to `Printer Settings` -> `General` -> `Capabilities` -> `Extruders`, and set it to 4
2. Enable the `Single Extruder Multi Material` checkbox
<img width="1156" alt="Screenshot 2024-05-06 at 4 34 26 PM" src="https://github.com/3DCoded/3dchameleon-klipper/assets/69043333/dc90da36-7c19-4279-bd9d-8fe929b1f354">

3. In your Klipper `PRINT_START` macro, add the following **BEFORE** your purge line:
```
RESET_CHAMELEON
G4 P1000
PULSE_CHAMELEON PULSES=7
G4 P1000
PULSE_CHAMELEON PULSES={params.INITIAL_EXTRUDER+1}
LOAD_CHAMELEON
SET_CHAMELEON_STATE P={params.INITIAL_EXTRUDER} L=-1
G1 E65 F1000; Change this to your extruder to hotend distance
```
4. Back in PrusaSlicer, in `Custom G-Code` -> `Start G-Code`, pass the parameter `INITIAL_EXTRUDER` to your `PRINT_START` macro:
```
PRINT_START other_parameters... INITIAL_EXTRUDER=[initial_extruder]
```
5. In your Klipper `PRINT_END` macro, add the following **BEFORE** your printer cools down:
```
{% set saved = printer.save_variables.variables %}
{% set p = saved.prev_ext %}
QUICK_TIP_SHAPING MOVES=3; change this to however any moves works for your filaments
PULSE_CHAMELEON PULSES=6
UNLOAD_CHAMELEON TOOL={p}
```
6. Back in PrusaSlicer, in your `Tool Change G-Code` section, put the following:
```
SET_CHAMELEON_STATE L={layer_num}
{if previous_extruder > -1}
QUICK_TIP_SHAPING MOVES=[filament_loading_speed_start[previous_extruder]]
{endif}
T{next_extruder}
SET_CHAMELEON_STATE P={next_extruder}
```
7. In `Single Extruder MM Setup`, set all the fields **EXCEPT** `Purging Volume` to 0
8. Optionally, enable `High extruder current on filament swap`
<img width="1145" alt="Screenshot 2024-05-06 at 4 59 03 PM" src="https://github.com/3DCoded/3dchameleon-klipper/assets/69043333/d8b842cf-2f1c-4968-84d9-a81bcc56e050">

9. In `Filament Settings` -> `Advanced` -> `Toolchange Parameters with single extruder MM printers`, set all the values to 0 **EXCEPT** `Purge Volume Multiplier`
10. Open `Ramming settings...` and set `Total ramming time (s)` to 0, then hit `OK`
11. For each of your filament presets, set your `Loading speed at the start` to however many `MOVES` works for your filament with `QUICK_TIP_SHAPING`

<img width="1144" alt="Screenshot 2024-05-06 at 5 04 44 PM" src="https://github.com/3DCoded/3dchameleon-klipper/assets/69043333/1567cac6-de48-4032-ae6a-8a861ddb4f8d">
<img width="855" alt="Screenshot 2024-05-06 at 5 05 11 PM" src="https://github.com/3DCoded/3dchameleon-klipper/assets/69043333/1fad3abb-4fc1-4acf-a55b-d9dce635e238">
