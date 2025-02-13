1. Keeping the System Updated

It is important to periodically update both the Raspberry Pi OS and the Chapter Display codebase.
1.1 Updating Raspberry Pi OS & Dependencies

Run the following commands on both the Player Pi and LED Pi:

sudo apt update && sudo apt upgrade -y

This will:

    Update the package list to check for the latest versions.
    Upgrade all installed software to their latest versions.

🔹 Reboot the system after upgrading to apply changes:

sudo reboot

1.2 Pulling the Latest Code from GitHub

If any changes have been made to the Chapter Display repository, you will need to pull the latest updates.
Step 1: Navigate to the Chapter Display Directory

cd ~/ChapterDisplay

Step 2: Pull the Latest Changes

git pull origin main

This will fetch and merge the newest updates into your local system.
Step 3: Restart the System to Apply Changes

sudo reboot

After rebooting, the system should be running with the latest updates.

2. Reinstalling on a New Raspberry Pi

If you need to set up a fresh Raspberry Pi, follow these steps.
2.1 Flash Raspberry Pi OS

If you're setting up a new Pi, start by flashing the latest Raspberry Pi OS onto an SD card using:

    Raspberry Pi Imager: https://www.raspberrypi.com/software/

After flashing, insert the SD card into the Raspberry Pi, boot up, and open a terminal.

2.2 Installing Chapter Display on Player Pi

On the Player Pi, copy and paste the following command into the terminal:

    cd ~ && curl -O https://raw.githubusercontent.com/ThatOneTechnicalGuy/ChapterDisplay/main/setup_player.sh && chmod +x setup_player.sh && sudo bash setup_player.sh



This will:

    Download the setup script directly from the repository.
    Make the script executable.
    Automatically install all dependencies and configure the Player Pi.

🔹 Reboot after installation:

sudo reboot


2.3 Installing Chapter Display on LED Pi

On the LED Pi, copy and paste the following command into the terminal:

    cd ~ && curl -O https://raw.githubusercontent.com/ThatOneTechnicalGuy/ChapterDisplay/main/setup_led.sh && chmod +x setup_led.sh && sudo         
    bash setup_led.sh

This will:

    Download the LED setup script.
    Make the script executable.
    Install all necessary dependencies for LED control.

🔹 Reboot after installation:

sudo reboot

3. Verifying the Installation

After rebooting, check that both Player Pi and LED Pi are working correctly.
3.1 Start Player Pi & LED Pi Scripts

Run the following:

python3 Player_PI.py &
python3 receiver.py &

If no errors appear, the system is running correctly.
3.2 Test Signals & LEDs

To confirm everything is working:

python3 send.py

    The LEDs should respond to signals from the Player Pi.


