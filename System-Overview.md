How the System Works

Chapter Display is an interactive multimedia system that responds to sensor inputs and triggers video playback with corresponding LED feedback.

The system consists of two Raspberry Pis, each handling a specific task:

    Player Pi
        Detects sensor input (pressure pads, motion sensors, or other triggers).
        Plays a corresponding video when a sensor is activated.
        Sends a signal to the LED Pi to indicate which station was triggered.

    LED Pi
        Listens for signals from the Player Pi.
        Controls LED strips, changing colors to match the station that was activated.
System Flowchart:
![image](https://github.com/user-attachments/assets/60be0780-4737-4b59-820e-2b8ad3b659dc)

Real-Time Example of System Workflow

    a pressure pad triggered.
    Player Pi detects the activation and plays the correct video.
    Player Pi sends a signal to the LED Pi.
    LED Pi receives the signal and changes the LEDs to green.
    The LED Pi resets the LEDs back to red after 5 seconds.