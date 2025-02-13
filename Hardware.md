Hardware Setup
Below are the GPIO pin assignments for both the Player Pi and LED Pi.
![image](https://github.com/user-attachments/assets/6c15bc03-e019-43ac-97da-043846c44543)
![image](https://github.com/user-attachments/assets/43d69dcb-f277-45d6-b56e-13d365ca34f7)

Each Raspberry Pi has specific components connected to it:

    Player Pi: Manages sensor inputs and sends signals to the LED Pi.
    LED Pi: Receives signals and controls the LED strips.

Wiring Instructions
1. Powering the System

    Use a 5V 3A+ power adapter for each Raspberry Pi.
    The NeoPixel LED strip should have its own dedicated 5V power source, especially if using long LED strips.
    Ensure all devices share a common ground (GND) for proper signal transmission.

2. Connecting the Sensors (Player Pi Only)

    The pressure sensors are wired to the Player Pi GPIO pins.
    Each sensor has three wires:
        Power (3.3V): Connects to the Pi’s 3.3V pin.
        Signal (GPIO Input): Connected to specific GPIO pins on the Player Pi.
        Ground (GND): Connected to any GND pin on the Player Pi.

3. Connecting the LED Strip (LED Pi Only)

    The NeoPixel LED strip is controlled by the LED Pi, NOT the Player Pi.
    Connections:
        Data Line (GPIO 18): Sends control signals.
        Power (5V): Connects to a separate 5V power source.
        Ground (GND): Must be connected to the Pi’s GND.

4. Connecting Player Pi to LED Pi

    The Player Pi and LED Pi communicate using GPIO pins.
    The Player Pi sends a HIGH signal to the LED Pi whenever a video plays.
    These signals do not require external resistors, as the Raspberry Pi uses internal pull-down resistors.
5. Testing the System

Before running the full program, test the LED Pi first to ensure it can receive signals and control the LED strip properly. Then, test the Player Pi to confirm it sends signals correctly.
5.1 Testing LED Pi Signal Reception & LED Control

On the LED Pi, run the receiver.py script:

python3 receiver.py

This script will:

    Continuously listen for incoming signals from the Player Pi.
    When a signal is received, the corresponding LED strip should turn GREEN for 5 seconds.
    If no signal is received, all LEDs should remain RED or off.

Expected Behavior:

    The LEDs will stay RED by default.
    When the Player Pi sends a signal, the corresponding LED strip will turn GREEN for 5 seconds.

If the LEDs do not react to signals, ensure:

    The LED strip is wired correctly.
    The LED Pi is powered and running.
    The common ground between the Player Pi and LED Pi is properly connected.

5.2 Testing Player Pi Signal Transmission

Once the LED Pi is confirmed to be working, test the Player Pi’s ability to send signals.

Run the send.py script on the Player Pi:

python3 send.py

This script will:

    Send HIGH signals to the LED Pi one by one.
    Hold each signal for 2 seconds before turning it off.
    If working correctly, the corresponding LED should turn GREEN for 2 seconds before turning off.

Expected Behavior:

    Each time the script sends a signal, the LED Pi should receive it and update the LED strip accordingly.
    You should physically see the LEDs turning GREEN and then back to RED after each signal.

If no LEDs light up:

    Double-check the wiring between Player Pi and LED Pi.
    Run:

gpio readall

to verify that the Player Pi is sending signals.
Try manually toggling a GPIO pin:

    gpio -g mode 17 out
    gpio -g write 17 1

    If the LED does not turn GREEN, there is likely a wiring issue.

