# Overview

![](assets/synaptics-4mic-header.jpg)

This guide provides step-by-step instructions for setting up the **AudioSmart® 4-Mic Development Kit for Amazon AVS** with a Raspberry Pi 3 (RPi 3).

When complete, you'll have a fully functioning Amazon AVS prototype that uses the AudioSmart® 4-Mic Development Kit for Amazon AVS as an audio front end.

---

# Required Hardware

To setup the **AudioSmart® 4-Mic Development Kit for Amazon AVS**, you will need:

1. **AudioSmart® 4-Mic Development Kit for Amazon AVS** - [Buy](https://www.synaptics.com/partners/amazon/ds20924)
2. **Raspberry Pi 3** - Buy at Amazon - [RPi 3](http://a.co/91FkSf3)
3. **Micro SD Card** (Minimum 8GB, Recommended 16 GB) - You will need Raspbian Stretch with Desktop, which you can download and install on your SD card (follow instructions [here](#step-1-download-and-write-the-raspbian-stretch-os-to-an-sd-card)).
4. **External Speaker** with 3.5mm audio cable - [Buy on Amazon](http://a.co/5AJw6Fb)
5. A **USB Keyboard & Mouse**, and an external **HDMI Monitor** to connect to the Raspberry Pi 3.
6. **Internet connection (LAN or WLAN)**

---

# Step-by-Step Setup Summary

Part A. Hardware Setup
* [Step 1](#step-1-establishing-hardware-connections-between-the-cx20924-evk-and-the-microphoneled-module). Establishing hardware connections between the CX20924 EVK and the Microphone/LED module

Part B. Software Setup
* [Step 1](#step-1-download-and-write-the-raspbian-stretch-os-to-an-sd-card): Download and write the Raspbian Stretch OS to an SD card]
* [Step 2](#step-2-install-configure-and-build-the-sdk): Install, Configure, and build the SDK

## Part A. Hardware Setup

### Step 1. Establishing hardware connections between the CX20924 EVK and the Microphone/LED module

Make the following hardware connections between the CX20924 EVK board, the Microphone/LED module, and the RPi 3 (Connections between the CX20924 EVK and Microphone / LED module are already established.) 

![](assets/Kit_final_2.jpg)

1. Connect the cable assembly to the GPIO pins on the RPi. Align the sticker labeled ‘1’ with physical pin 1 on the RPi 3.

![](assets/Plugging_IO_to_Pi_2.jpg)

2. Connect output of 4-Mic processed signal

	a. Use the USB cable to connect J4 on the CX20924 EVK board to an USB port on the RPi 3.
	
	![](assets/Plugging_in_USB_2.jpg)
	
3. Connect the powered speakers to the LineOut port. 

	a. Connect the 3.5mm jack from the powered speakers to J8 (labeled LINEOUT) on the CX20924 EVK board.
	
	![](assets/Plugging_in_Audio_2.jpg)
	
4. Using the HDMI and USB ports on the RPi 3, connect the RPi 3 to the monitor, keyboard, and mouse. 

When assembled, your setup should look like this:

**Note:** The unit should be placed on top of the speakers, with some material, such as putty or foam, in between to minimize vibrations from the speaker.

![](assets/speaker-mounted.jpg)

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

1. Insert the microSD card with the Raspbian Stretch OS installed in the RPi 3.

2. Connect the 5V supply to the J1 connector on the CX20924 EVK board. Use the +5V power supply included with the kit to power the CX20924 EVK board, Microphone / LED module, and the RPi 3. 

**Note:** Power to the RPi 3 is provided from the CX20924 EVK board and the microUSB power on the RPi 3 is not used.

![](assets/Module_Connected_17.jpg)

3. When the desktop loads, establish a WLAN or LAN connection. If using a WLAN connection, click on the network icon and select the desired network. 

4. Open a terminal and send the following command to get the files necessary for installing the SDK.

	`git clone https://github.com/conexant/avs-device-sdk.git`

![](assets/step1.jpg)

5. Once the files are downloaded, go into the avs-device-sdk directory and run the install.sh script

	`cd avs-device-sdk`
	
	`bash install.sh`

![](assets/step3.jpg)

6. You will need to provide your account credentials, answer several prompts, and acknowledge the Sensory license agreement. Once the Sensory license agreement is complete, the installation will take a few hours to finish.

**Note**: Prior to this step you must have a registered product. Follow these [instructions](https://github.com/alexa/alexa-avs-sample-app/wiki/Create-Security-Profile) to register your product and create a security profile.

![](assets/step4.jpg)

![](assets/step5.jpg)

![](assets/step6.jpg)

**For the 4-Mic setup, ensure option '2' is selected for the following screen:**

![](assets/step7.jpg)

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

Open a terminal and send the following command to run the SDK sample app:

`bash run.sh`
	
![](assets/step9_running.jpg)

When the sample app is ready to be used, you should see the following screen:

![](assets/step9_running2.jpg)

---