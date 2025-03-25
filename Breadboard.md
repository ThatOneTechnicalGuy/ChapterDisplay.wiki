Overview-This is a side avenue, the use of a breadboard is no longer included in the project.

In this project, the breadboard is used exclusively for power and ground distribution to:

```LED's```
&
```Sensors```

All data lines are wired directly between GPIO pins on Player Pi, LED Pi, and sensors to maintain signal integrity and minimize interference.

We use a large breadboard featuring multiple power (+) and ground (-) rails, allowing both LEDs and sensors to have dedicated 5V and ground lines.


The breadboard is structured as follows:

1️⃣ Power and Ground Assignment

Sensors | 5V (Pin 2) from Player Pi | GND (Pin 6) from Player Pi

LEDs | 5V (Pin 4) from LED Pi | GND (Pin 14) from LED Pi

Each component is assigned its own dedicated power and ground rail to prevent voltage drops or interference.

2️⃣ Breadboard Power Rails

We are using a large breadboard with multiple rails for organized power distribution:

    Top Red Rail → 5V from Player Pi (Pin 2) for Sensors
    Top Blue Rail → Ground from Player Pi (Pin 6) for Sensors
    Bottom Red Rail → 5V from LED Pi (Pin 4) for LEDs
    Bottom Blue Rail → Ground from LED Pi (Pin 14) for LEDs

This separation ensures stable voltage to both subsystems.

Why We Route Only Power and Ground Through the Breadboard

🚀 Maximized Signal Stability:

    Data lines are not routed through the breadboard to prevent signal degradation, crosstalk, or interference.
    Each sensor connects directly to Player Pi GPIOs, and LED control is handled directly by LED Pi GPIOs.

🔹 Organized Wiring:

    Using separate power and ground rails ensures clean wiring without excessive crossover.

🔹 Scalability:

    The breadboard layout supports expansion, making it easy to add additional sensors or LED strips if necessary.

![image](https://github.com/user-attachments/assets/1fc64ade-0441-4dc0-83c2-4742bdf30be7)

Note that all ground pins for the LED's & Sensors should be plugged into their respective ground rails following the ground pin to its respective PI

