# Bootable device
This section covers the setup of the operating system.
## Raspberry Pi Imager
To keep things simple, I recommend using the Raspberry Pi Imager to flash the Raspbian (RPi distro of Linux) image.
### Step 1
Install [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
### Step 2
Insert your micro-SD card into your PC.
### Step 3
Launch RPi Imager, and select the OS. I recommend "Raspberry Pi OS Lite (64-bit)" Bullseye. There is no guarantee if bullseye is not chosen...
![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/656fd6aa-9354-4b3e-96b3-1b5294893bc5)
![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/d7f5cf76-6711-481d-985e-a731be423584)
### Step 4
Select your inserted micro-SD card as the storage device.
### Step 5
Settings should correspond to the screenshot below:
The hostname and username and password can be whatever you like. Just remember it...
You should know the passeword to EMSS wifi ;)
![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/40791d88-b19c-458c-bad7-17fd6fc1983e)

![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/bf1ec01d-345a-421f-9fac-a54b7fd6b003)
### Step 6
Write the image to the micro-SD card:
NOTE: This will wipe any data on the micro-SD card!
![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/91715205-2240-4753-8687-7ff1af8e26ce)
Wait til the verification is complete before removing.
### Step 7
When the -microSD card is ready, insert it into the Raspberry Pi and apply power. Connect to the device by opening a cmd and entering the command in the screenshot below:
Relplace hostname@username with whatever you chose.
![image](https://github.com/AlecRobinGould/purgeJigPii/assets/95220293/b680997b-fb70-42d6-9063-f3b09c1ce3c6)
If ssh connects successfully, answer yes to any questions (nothing suspicious ;)), and enter your password and proceed to the next step.
If ssh does not connect, wait 1 minute and try again. After 5 minutes, go back to step 2.

# Install packages

Type in the following commands:
sudo apt install git
sudo apt install python3-pip
pip3 install -r List_of_dependencies.txt
sudo apt-get install screen


# Configurations
### Step 1
change in /boot/config.txt dtparam=i2c_arm=on,i2c_arm_baudrate=400000 #100kHz seems to work too. Do this by typing:
sudo nano /boot/config.txt
### Step 2
Then use the arrows to change this above parameters
Press "control+x", then "y", then "Enter"
### Step 3
now reboot:
sudo reboot
### Step 4
Reconnect via SSH once the Pi boots.
