Hardware Setup
Below are the GPIO pin assignments for both the Player Pi and LED Pi.
![player_pi_gpio_mapping_updated](https://github.com/user-attachments/assets/1995c8d2-8954-455b-90b3-251153d0ca81)
![led_pi_gpio_mapping_updated](https://github.com/user-attachments/assets/afefc600-91f1-4b28-88bc-9b940bfcd459)

Each Raspberry Pi has specific components connected to it:

    Player Pi: Manages sensor inputs and sends signals to the LED Pi.
    LED Pi: Receives signals and controls the LED strips.

Wiring Instructions
1. Powering the System

    Use a 5V 3A+ power adapter for each Raspberry Pi.
    The NeoPixel LED strip should have its own dedicated 5V power source, especially if using long LED strips.
    Ensure all devices share a common ground (GND) for proper signal transmission.

📌 Breadboard Usage-NOTE this is all legacy and no longer used in the project refer to only if using a breadboard:

    The breadboard is used for power and ground distribution to both the sensors and LED strip.
    The system has separate power and ground rails for each component:
        Sensors:
            5V (Pin 2) from Player Pi → Breadboard Power Rail (Top Red Line)
            GND (Pin 6) from Player Pi → Breadboard Ground Rail (Top Blue Line)
        LEDs:
            5V (Pin 4) from LED Pi → Breadboard Power Rail (Bottom Red Line)
            GND (Pin 14) from LED Pi → Breadboard Ground Rail (Bottom Blue Line)

For more details, see the [Breadboard Page](https://github.com/ThatOneTechnicalGuy/ChapterDisplay/wiki/Breadboard).
2. Connecting the Sensors (Player Pi Only)

    The pressure sensors are wired to the Player Pi GPIO pins.
    Each sensor has three wires:
        Power (5V): Connected to the Player Pi’s Pin 2 via the Breadboard Power Rail.
        Signal (GPIO Input): Directly connected to specific GPIO pins on the Player Pi.
        Ground (GND): Connected to the Player Pi’s Pin 6 via the Breadboard Ground Rail.

For the exact GPIO assignments, refer to the GPIO pin mapping above.
3. Connecting the LED Strip (LED Pi Only)

    The NeoPixel LED strip is controlled exclusively by the LED Pi.
    Connections:
        Data Line (GPIO 18, Pin 12): Sends LED control signals.
        Power (5V, Pin 4 on LED Pi): Connected via the Breadboard Power Rail.
        Ground (GND, Pin 14 on LED Pi): Connected via the Breadboard Ground Rail.

For power rail assignments, refer to the [Breadboard Page](https://github.com/ThatOneTechnicalGuy/ChapterDisplay/wiki/Breadboard).
4. Connecting Player Pi to LED Pi

    The Player Pi and LED Pi communicate using GPIO pins.
    The Player Pi sends a HIGH signal to the LED Pi whenever a video plays.
    These signals do not require external resistors, as the Raspberry Pi uses internal pull-down resistors.

5. Testing the System

Before running the full program, test the LED Pi first to ensure it can receive signals and control the LED strip properly. Then, test the Player Pi to confirm it sends signals correctly.
5.1 Testing LED Pi Signal Reception & LED Control

On the LED Pi, run the receiver script:

python3 receiver.py

📌 This script will:
✅ Continuously listen for incoming signals from the Player Pi.
✅ When a signal is received, the corresponding LED strip should turn GREEN for 5 seconds.

Expected Behavior:

    The LEDs will stay RED by default.
    When the Player Pi sends a signal, the corresponding LED strip will turn GREEN for 5 seconds.

Troubleshooting if LEDs do not react:

    Check wiring between LED Pi and LED strip.
    Ensure the LED Pi is powered and running.
    Verify that the common ground between Player Pi and LED Pi is properly connected.

5.2 Testing Player Pi Signal Transmission

Once the LED Pi is confirmed to be working, test the Player Pi’s ability to send signals.

Run the send script on the Player Pi:

python3 send.py

📌 This script will:
✅ Send HIGH signals to the LED Pi one by one.
✅ Hold each signal for 2 seconds before turning it off.
✅ If working correctly, the corresponding LED should turn GREEN for 2 seconds before turning off.

🧪 Density Sensor Wiring

The five density (pressure) sensors are wired to the Player Pi using the Normally Closed (NC) relay terminals to ensure fail-safe signaling. If a sensor is triggered or disconnected, the GPIO pin will detect the state change.

    Power (VCC) is daisy-chained across all sensors and comes from Pin 2 (5V) on the Player Pi.

    Ground (GND) is also shared and connected to Pin 6 (GND) on the Player Pi.

🔗 Signal Wiring (GPIO)

The signal lines from each relay (COM side) are connected to the following GPIO pins on the Player Pi:

    Sensor 1 → GPIO 6 (Pin 31)

    Sensor 2 → GPIO 13 (Pin 33)

    Sensor 3 → GPIO 19 (Pin 35)

    Sensor 4 → GPIO 26 (Pin 37)

    Sensor 5 → GPIO 5 (Pin 29)


Expected Behavior:

    Each time the script sends a signal, the LED Pi should receive it and update the LED strip accordingly.
    You should see the LEDs turning GREEN and then back to RED after each signal.

Final Notes

    All data lines run directly via GPIO pins, NOT through the breadboard.
    The breadboard is exclusively used for power and ground distribution.
    The sensors and LED strip have separate power and ground rails for stable operation.

📌 For a detailed breakdown, visit the [Breadboard Usage Page](https://github.com/ThatOneTechnicalGuy/ChapterDisplay/wiki/Breadboard).

