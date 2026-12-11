# Automated Water Level Controller

A low-cost analog controller that keeps a water tank filled automatically. Conductive probes sense the water level, and a 555 timer IC switches the pump **on at low level** and **off at high level**, preventing overflow and dry runs without a microcontroller.

Group project, Department of CSE, Bangladesh University of Professionals (2024).

![Prototype](images/1.jpeg)

## How it works
1. **Low level:** the bottom probe loses contact with the water. This triggers pin 2 of the 555 timer, which drives its output HIGH.
2. **Driver stage:** a BC547 NPN transistor amplifies the 555 output to energize a 12 V relay. The relay switches the pump motor on.
3. **High level:** the top probe touches the water. This pulls the 555 reset pin (pin 4) LOW, so the output drops to 0 V and the pump turns off.
4. **Protection:** a 1N4007 flyback diode across the relay coil absorbs back-EMF and protects the transistor.

```
Power Supply → IC 555 → BC547 → Relay (+1N4007) → Pump → Tank → Probes → IC 555
```

## Components
| Component | Details |
|---|---|
| 555 Timer IC | Core control logic (trigger / reset) |
| Conductive probes | Low-level and high-level sensing |
| BC547 transistor | Relay driver |
| 12 V relay | Isolates the control circuit from the pump |
| 1N4007 diode | Flyback protection |
| Resistors | 1 kΩ, 22 kΩ ×2, 180 kΩ, 1 MΩ ×2 |
| Capacitor | 100 nF (104) |
| Submersible mini pump, breadboard, wires | – |

## Results
The prototype was built on a breadboard and tested with a submersible pump moving water between two containers. The pump started automatically when the level fell below the low probe and stopped when it reached the high probe, with no manual intervention.

## Repository structure
```
images/   Photos of the working prototype
report/   Project report and objectives-attainment report (PDF)
```

## Future work
Microcontroller-based control (e.g. Arduino) and IoT monitoring of the tank level.

## Team
Paromita Chanda, Shanjida Afrin, Nusrat Jahan
