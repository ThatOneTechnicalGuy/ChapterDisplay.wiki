1. LEDs Are Not Lighting Up (LED Pi Issue)
Possible Causes & Fixes:

✔ Check Power & Ground:

    The LED strip should have its own 5V power supply.
    The GND (Ground) of the LED strip must be connected to the GND of the Raspberry Pi.

✔ Check GPIO Wiring for the LED Data Signal:

    The LED data pin must be connected to GPIO 18 (Pin 12) on the LED Pi.
    Ensure no loose connections exist.

✔ Check If LED Pi is Receiving Signals:

    Run the receiver test script on the LED Pi:

    python3 receiver.py

        If the script is running but LEDs do not change, check whether the Player Pi is sending signals.

✔ Run the Signal Transmission Test from Player Pi:
If the LEDs remain unresponsive, test whether the Player Pi is sending signals by running:

python3 send.py

    If the LEDs respond, the issue is with the sensor input or Player Pi script.
    If the LEDs do not respond, the problem is between the Player Pi and LED Pi wiring.

2. No Signal from Player Pi (Player Pi Issue)
Possible Causes & Fixes:

✔ Check If the Player Pi is Running the Script Correctly:
Start the Player Pi manually:

python3 Player_PI.py

    Press a pressure sensor and check if the corresponding video plays.
    If no video plays, the sensor or GPIO detection may be faulty.

✔ Ensure Player Pi is Sending Signals to LED Pi:

    Run the send.py script:

    python3 send.py

    If the LEDs do not respond, the issue is between the Player Pi and LED Pi wiring.

✔ Check If the Sensor Input is Being Recognized:

If videos are not playing when a sensor is pressed, there may be an issue with sensor detection.

python3 sensor_test.py

When you press a sensor, it should print which sensor is active.
If no output appears, check if the sensor is wired correctly.
3. The System is Running, But No Videos Are Playing
Possible Causes & Fixes:

✔ Check If VLC is Installed and Working:

✔ Ensure Video Files Are in the Correct Folder:

    If the videos are missing, place them in the folder and try again.

✔ Verify File Compatibility:

     project supports:
        MP4 (H.264 preferred)
        AVI, MKV, MOV, WEBM, WMV
    Convert videos using:

    python3 FileTypeConversion.py

Final Debugging Checklist

✅ Check all power and ground connections.
✅ Run the signal test (send.py) on Player Pi.
✅ Run the receiver script (receiver.py) on LED Pi.
✅ Run the sensor test (sensor_test.py) to confirm sensors work.
✅ Ensure VLC is correctly playing video files.
✅ Ensure Screen Resolution matches resolution of the Video Files

If issues persist, retrace wiring connections and test each component individually before running the full system. 🚀
