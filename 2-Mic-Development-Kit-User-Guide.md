# Overview

![](assets/synaptics-2mic-header.jpg)

This guide provides step-by-step instructions for setting up the **AudioSmart® 2-Mic Development Kit for Amazon AVS** with a Raspberry Pi 3 (RPi 3).

When complete, you'll have a fully functioning Amazon AVS prototype that uses the AudioSmart® 2-Mic Development Kit for Amazon AVS as an audio front end.

---

## Required Hardware

Before you get started, let's review what you'll need:

1. **AudioSmart 2-Mic Development Kit for Amazon AVS** - [Buy](https://www.synaptics.com/partners/amazon/ds20921)
2. **Raspberry Pi 3** - Buy at Amazon - [RPi 3](https://amzn.com/B01CD5VC92)
3. **Micro-USB power cable** for RPi 3.
4. **Micro SD Card** (Minimum 8 GB, Recommended 16 GB) - You will need Raspbian Stretch with Desktop, which you can download and install on your SD card (follow instructions [here](#step-1-download-and-write-the-raspbian-stretch-os-to-an-sd-card)). 
5. **External Speaker** with 3.5mm audio cable - [Buy on Amazon](http://amzn.com/B007OYAVLI)
6. A **USB Keyboard & Mouse**, and an external **HDMI Monitor** to connect to the RPi 3.
7. **Internet connection (LAN or WLAN)**

---

# Step-by-Step Setup Summary

Part A. Hardware Setup
* [Step 1](#step-1-establishing-hardware-connection-between-the-evk-and-rpi-3) Establishing hardware connections between the EVK and RPi 3 

Part B. Software Setup
* [Step 1](#step-1-download-and-write-the-raspbian-stretch-os-to-an-sd-card): Download and write the Raspbian Stretch OS to an SD card
* [Step 2](#step-2-install-configure-and-build-the-sdk): Install, Configure, and build the SDK

## Part A. Hardware Setup

### Step 1. Establishing hardware connection between the EVK and RPi 3 
	
Make the following hardware connections between the CX20921 evaluation board and the RPi 3 (not
provided with the kit), refer to the images below.

1. Connect the 3.5mm audio jack on the RPi 3 (J7) to LINEIN on the CX20921 evaluation board (J25).
2. Connect audio jack, J3, (Line Out labeled as HP) on the CX20921 evaluation board to a powered
speaker.
3. Connect the microphone module (attach two microphones to the microphone board) to the CX20921
evaluation board (J19).
	a. Spacing between the left MIC and right MIC should be set to 55mm with the preloaded configuration. Refer to Figure 4 on page 7.
	b. Software tool (FCP Essential) will be provided for mic distance adjustment between 30mm - 120mm
4. Connect the audio path from micro USB (J1) to USB port on RPi 3.
5. Using the Cable Assembly, connect GPIO1 at pin 2.14 from CX20921 evaluation board to J8.pin13 on the RPi 3, and the other wire from the Cable Assembly to Ground (GND) at pin 2.15 from the CX20921 evaluation board to J8.pin14 on RPi 3.
6. Connect the power supplies for both the CX20921 evaluation board, (J10, +5V power supply included) and the RPi 3 (J1).
	a. Switch the power switch (SW3) to turn on the CX20921 evaluation board.
	b. LED D6 (5VLED) will turn on when there is power on the board.

	**Proper speaker selection will enhance overall performance.** Please refer to the [External Loudspeaker Guidelines and Recommendation for Smart Speaker Applications](https://www.synaptics.com/sites/default/files/External-Loudspeaker-Guidelines.pdf) document for additional info.
	
![](assets/EVK-info-photo-01.png)

![](assets/EVK-info-photo-02.png)

![](assets/EVK-info-photo-03.png)

---

## Part B. Software Setup

### Step 1: Download and write the Raspbian Stretch OS to an SD card

**Using Win32DiskImager**

1. Format the SD card. This can be done by going to the ‘Computer’ folder and right clicking on the SD card. Click ‘Format…’ to display the format options. When reformatting, make sure the File system is FAT32 or FAT.

![](assets/format_sd_card_3.png) 

2. Download the Raspbian Stretch with Desktop OS. The zip file is located at the following link: http://downloads.raspberrypi.org/raspbian/images/raspbian-2017-09-08/

3. Unzip and write the downloaded image to the SD card using Win32DiskImager. This tool can be found at the following link: https://sourceforge.net/projects/win32diskimager/

4. Run the Win32DiskImager to write the image to the SD card.

![](assets/write_Raspbian_OS.png) 

<pre>
a. Select the path to choose an image by clicking the subdirectory icon in the <b>Image File</b> field.
b. Select the device drive in the <b>Device</b> drop down menu to write the Raspbian OS.
c. Click <b>Write</b> to write the image to the SD card.
</pre>

5. When you get a pop-up message 'Write Successful', the Raspbian OS is ready.

--- 

### Step 2: Install, Configure, and build the SDK

1. Insert the microSD card with the Raspbian Stretch OS installed in the RPi 3. Connect the HDMI monitor, keyboard, and mouse to the RPi.

2. Connect the power supplies for both the CX20921 evaluation board and the RPi 3. The desktop will display on the RPi 3 shortly after powered on.

3. When the desktop loads, establish a WLAN or LAN connection. If using a WLAN connection, click on the network icon and select the desired network. 

4. Open a terminal and send the following command to get the files necessary for installing the SDK.

	`git clone https://github.com/conexant/avs-device-sdk.git`

![](assets/step1.jpg)

5. Once the files are downloaded, go into the avs-device-sdk directory and run the install.sh script

	`cd avs-device-sdk`
	
	`bash install.sh`

![](assets/step3.jpg)

6. You will need to provide your account credentials, answer several prompts, and acknowledge the Sensory license agreement. Once the Sensory license agreement is complete, the installation will take less than an hour to finish.

**Note**: Prior to this step you must have a registered product. Follow these [instructions](https://github.com/alexa/alexa-avs-sample-app/wiki/Create-Security-Profile) to register your product and create a security profile.

![](assets/step4.jpg)

![](assets/step5.jpg)

![](assets/step6.jpg)

**For the 2-Mic setup, ensure option '1' is selected for the following screen:**

![](assets/step7-for2mic.jpg)

7. When the setup is complete, you will see a message prompting you to open a browser and go to http://localhost:3000 . 

When you navigate to the page, you will be asked to login with your Amazon account credentials. After logging in, you should see the page below:

![](assets/step8.jpg)

**Note**: If you run into issues accessing http://localhost:3000 verify internet connectivity. Else, check if the Allowed Origins/Allowed Return URLs are configured properly. (See Step 3 under Security Profile [here](https://github.com/alexa/alexa-avs-sample-app/wiki/Create-Security-Profile)

8. Once you have logged in to your Amazon account, you should see the following message in the terminal. You are done with the setup and ready to run the sample app! 

**Note: Reboot the RPi 3 before running the setup**

![](assets/step8_1.jpg)

---

### Step 3: Running the AVS SDK sample app

Prior to completing the steps described in this section, the following tasks should be completed:

* Raspbian Stretch OS loaded onto the microSD card
* HDMI monitor, keyboard, and mouse are connected
* LAN or WLAN connection has been established
* Hardware setup complete
* The install.sh has been run and is finished

Configure volume settings before running the SDK sample app. Open a terminal and send the following command:

`alsamixer`

Configure the volume setting for the <b>bcm2835 ALSA</b> sound card as well as the <b>I2S RX 16K TX 48K</b> sound card. Refer to screen captures below:

![](assets/alsamixer_1.png)

![](assets/alsamixer_2.jpg)

![](assets/alsamixer_3.jpg)

After configuring both cards, exit the alsamixer and send the command:

`sudo alsactl store`

![](assets/alsamixer_4.jpg)

Open a terminal and send the following command to run the SDK sample app:

`bash run.sh`
	
![](assets/step9_running.jpg)

When the AVS SDK sample app is ready to be used, you should see the following screen:

![](assets/step9_running2.jpg)

---