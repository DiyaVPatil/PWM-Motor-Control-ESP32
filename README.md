# ESP32 PWM Motor Controller
Custom PCB-based motor controller designed in KiCad for efficient PWM speed control of brushed DC motors using an ESP32 microcontroller. Originally I built it on perfboard to use for a custom vehicle project but since costs to manufacture PCB's are slightly pricey (ouch!), I left it as a perfboard project BUT I did make a KiCad PCB for if I do ever decide to finally fabricate one:) \
\
Also built a custom "Motor Dashboard" to actually set the desired speed in percentage (doing the PWM math behind the screen) and start/stop the motors. Offers individual motor control by connecting to the ESP32's wifi. 

## Features
- ESP32-based PWM motor control
- Adjustable motor speed (0–100% duty cycle)
- Logic-level MOSFET driver stage
- Flyback diode protection
- Battery-powered operation (3.7 V Li-ion)
- Compact custom PCB designed in KiCad (not fabricated, yet!)

## Hardware
1) ESP32 DevKit
2) IRLB8748
3) Schottky Diode
4) TP4056 & 3.7 V Li-ion Battery 
5) Coreless DC Motor (demo load)

## Project Timeline
### Version 1
Perfboard prototype built from KiCad schematic as a "proof-of-concept"

### Version 2
Final custom KiCad PCB, after making improvements from the perfboard prototype and following design principles 

## Future Improvements
Firstly, actually fabricate a PCB [if the costs weren't an arm and a leg:( ]
- Real-time speed feedback on an OLED display
- Battery percentage monitoring
- Current sensing
- Bluetooth control

## Repository Structure
Note that there is a functionality video available under images and BOM
```
ESP32-PWM-Motor-Controller/

firmware/
hardware/
kicad/
images and BOM/
docs/
README.md
```

## Author

Diya Patil\
UCR EE 29'
