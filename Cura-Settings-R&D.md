# Default Cura 4.5 ANET A8 Settings
* Bed dimentions: 220x220x240 mm
* Build plate shape: Recatangle
* Heatead bed: Check
* G-code flavor:Marlin
## PrintHead
* x_min:-20 mm
* y_min:-10 mm
* x_max: 10 mm
* y_max: 10 mm
* gantry Height: 0mm
* Number of Extruders: 1
## Nozzle Settings
* Nozzle size: 0.4 mm
* Nozzle offset x : 0 mm
* Nozzle offset x : 0 mm
* Material Diameter: 1.75 mm

## Start G-Code:
```
G28 ;Home
G1 Z15.0 F2000 ;Move the platform
```
## End G-Code:
```
M104 S0
M140 S0
G92 E80
G1 E-80 F2000
G28 X0 Y0
M84
```
```
https://www.youtube.com/watch?v=LEvmc4FFa90

Custom start stop
*** Cura Start GCODES:
G28 ;Home
M117 Auto level...
;G29 ;auto level. enable only if you have a probe!
G1 Z15.0 F6000 ;Move the platform down 15mm
G0 X0 Y0 F9000 ; Go to front
G0 Z0.4 ; Drop to bed
G92 E0 ; zero the extruded length
G1 X40 E25 F500 ; Extrude 25mm of filament in a 4cm line
G92 E0 ; zero the extruded length
G1 E-1 F500 ; Retract a little
G1 X80 F4000 ; Quickly wipe away from the filament line

M117 Printing...

*** Cura End GCODES:

G4 ; Wait
M220 S100 ; Reset Speed factor override percentage to default (100%)
M221 S100 ; Reset Extrude factor override percentage to default (100%)
G91 ; Set coordinates to relative
G1 F1800 E-3 ; Retract filament 3 mm to prevent oozing
G1 F3000 Z20 ; Move Z Axis up 20 mm to allow filament ooze freely
G90 ; Set coordinates to absolute
G1 X0 Y{machine_depth} F1000 ; Move Heat Bed to the front for easy print removal
M84 ; Disable stepper motors
```