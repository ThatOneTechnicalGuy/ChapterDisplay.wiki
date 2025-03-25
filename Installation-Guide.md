Installation Guide
Prerequisites
Hardware

    Raspberry Pi (x2 or x3, depending on your setup)
    Density sensors
    WS2812 (NeoPixel) LED strips
    HDMI display
    Power supply for Raspberry Pi
    SD card (at least 32GB recommended)
    Display(screen)

Software

    Raspberry Pi OS (latest)
    Python 3
    VLC Media Player
    rpi_ws281x (for LED control)
    RPi.GPIO (for GPIO interaction)
    ffmpeg (for video conversion)

Setup Steps

    Update System

sudo apt update && sudo apt upgrade -y

Install Required Packages

sudo apt install python3-pip vlc ffmpeg -y
pip3 install rpi_ws281x RPi.GPIO

Clone Repository

    git clone https://github.com/ThatOneTechnicalGuy/ChapterDisplay.git
    cd ChapterDisplay

    Set Up Video Files
        Place your video files in /home/pi/videos/
        Ensure filenames match those expected in Player_PI.py.

    Run the Program
        On Player Pi: python3 Player_PI.py
        On LED Pi: python3 LED_PI.py
        On Receiver Pi: python3 ReceiverPI2.py
If problems with installation remember this is the cmd for the ws281x library: pip install rpi_ws281x --break-system-packages
