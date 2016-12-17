# The Software Part

## First things first

These instructions are written for Raspbian Operating System and [Raspberry Pi 3 model B](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/). It's recommended that you start with a fresh copy of [Raspbian](https://www.raspbian.org/) (you can do this using [NOOBS](https://www.raspberrypi.org/downloads/noobs/)).

I recommend that you execute all the commands using a SSH terminal. You could alternatively plug keyboard, mouse and monitor directly to you Raspberry Pi. But as soon as you start testing the motion capabilities of your robot, it will become very easy to do this without other peripherals hanging around.

It's assumed that you have already installed Raspbian and configured it to use your wireless network. In case it's your first experience with it, try these links:

[Install NOOBS](https://www.raspberrypi.org/documentation/installation/noobs.md)

[Setting Wifi](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

[Enable SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/)

If you are working from a Windows machine, these instructions might be helpful:

[Install Putty](http://www.htpcbeginner.com/install-putty-on-windows/)

[Install WinSCP](https://winscp.net/eng/docs/installation)

[Install VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/)

[TightVNC for Windows](http://www.tightvnc.com/download.php)

There will be many places in instructions where you will have to edit some text files. There are many options available in Raspbian for editing a text file. I personally prefer using '**vim**' editor. As far as I known, Raspbian comes with an older version (**vi**). So I would suggest you install the newer version running:

    $ sudo apt-get install vim

There are good tutorials on Internet about using 'vim', such as this: [Getting started with Vim](https://scotch.io/tutorials/getting-started-with-vim-an-interactive-guide)



## Step 1: Update and Upgrade

As usual, you should start executing the following commands as root in order to make sure you have updated all installed packages and repository information.

    $ sudo apt-get update
    $ sudo apt-get upgrade
    
    
## Step 2: Camera and Video Streaming

This instruction supposes you have a Raspberry Camera Module. You can use either the [first model](https://www.raspberrypi.org/products/camera-module/) or the [second one](https://www.raspberrypi.org/products/camera-module-v2/).

Mount the camera module on your Raspberry Pi board. You can follow [these instructions](https://www.raspberrypi.org/learning/getting-started-with-picamera/worksheet/) if you need assistance with connections.

In case you didn't do it yet, enable the camera support using raspi-config.

    $ sudo raspi-config
    
Use the arrows keys to move to the camera option and select 'enable'.

After exiting and saving, it may ask to reboot.

There are several options available for making a video stream using your camera. Here we are going to use one of these options: [UV4L](http://www.linux-projects.org/uv4l/). This option has already been successfully tested with RoboToy. Other options may impose some additional changes to the source code.

In order to install **UV4L** in Raspberry Pi, execute:

    $ curl http://www.linux-projects.org/listing/uv4l_repo/lrkey.asc | sudo apt-key add -
    
Using some text editor or using shell commands, check and append if necessary the following line to the file at **/etc/apt/sources.list**:

    deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/ wheezy main
    
Then execute the following two lines to install UV4L and make it start at every boot:

    $ sudo apt-get update

    $ sudo apt-get install uv4l uv4l-raspicam uv4l-uvc uv4l-xscreen uv4l-mjpegstream uv4l-server uv4l-webrtc uv4l-raspicam-extras

Then use these commands to start, stop or restart this service (at this time you only need to 'start' it).

    $ sudo service uv4l_raspicam start

    $ sudo service uv4l_raspicam stop

    $ sudo service uv4l_raspicam restart


In order to increase the video streaming quality, applies a 'realtime' policy to it with:

    $ sudo chrt -a -r -p 99 `pgrep uv4l`

You can check if UV4L is properly listening to its default port (8080) by executing this command:

    $ sudo netstat -a -t --numeric-ports -p | grep 8080

You can test if everything is Ok with your camera and with UV4L by entering this URL in a browser with any computer on your network. Remember to change the address with the Raspberry Pi's one.

    http://<address>:8080/stream
    
If you were successful with the installation, there should be an interface with several options for using your camera, including Live video streaming.

Now you can change some of the configurations used by UV4L. You can change all settings using a text editor with the file  **/etc/uv4l/uv4l-raspicam.conf**

Alternatively you can change most of these settings using the web interface at port 8080. Note that you won't be able to change the resolution using the web interface if UV4L is running and streaming somewhere. Also note that some configuration option changes require the service to restart.

> If you change the port number used by UV4L in its configuration file, you will also need to change the corresponding information in RoboToy configuration file. By default RoboToy will look for the camera video streaming at port 8080.

For the purpose of playing with RoboToy, it's recommended that you keep low resolution settings in order to decrease network bandwidth and also decrease **lag**. If you are experiencing too much lag (there should be only a few milliseconds delay), use the minimum resolution settings.

For example, try these settings first and try to increase later.

    width = 320
    height = 200

For more information about UV4L installation and troubleshooting, see [this](http://www.linux-projects.org/uv4l/installation/).


## Step 3: Verify WiringPi installation

Current versions of Raspbian should include the package '[WiringPi](http://wiringpi.com/)'. In order to verify it, execute the following command line:

    $ gpio readall

It should display all your GPIO pins and the corresponding signal levels.

In case you need help installing or troubleshooting, see [this](http://wiringpi.com/download-and-install/).

Also make sure the Java port of WiringPi (called [Pi4j](http://pi4j.com/)) is also installed.

    $ ls /usr/share/bluej/userlib
    
The command above should list the binary libraries used by Pi4J. In the case it does not find it, look for Pi4J installation instructions [here](http://pi4j.com/install.html).


## Step 4: Install mDNS (multicast Domain Name System)

In order to make it easy to find your Raspberry Pi on your network without having to resort to its IP address number all the time, you may consider to install **Avahi mDNS daemon** on your Raspberry Pi. You may skip this step if you don't mind using IP address numbers all the time.

Execute this command:

    $ sudo apt-get install avahi-daemon
    
Now it's a good time to give your Raspberry Pi a proper name so that you can easily recognize it at your network. It's important in particular since you will probably configure more than one Raspberry Pi to use the same network, so each one could have a different name (e.g.: '**robotoy01**', '**robotoy02**', and so on).

Use a text editor with root privilege to edit the file **/etc/hostname**

There you should type the name you want for this robot. For example, let's say you entered '**robotoy**'.

Leave and save the text editor.

Open the file '**/etc/hosts**' also with root privilege.

Look for a line labeled 127.0.1.1, probably by the end of the file, and change its name accordingly.

For example, like this:

    127.0.1.1	robotoy
    
Remember to use the same name you used in '/etc/hostname' file.

Save and quit the text editor.

Execute the following commands in order to persist the changes after reboot:

    $ sudo /etc/init.d/hostname.sh

Reboot.

    $ sudo reboot

After that, you should be able to locate your Raspberry at your network using its name, followed by the '.local' suffix. Like this:

	robotoy.local
	
> If you are using Windows, you should note that Windows does not come out-of-the-box with the capability of resolving mDNS names. This means that you may not be able to find your Raspberry Pi using the name provided above, unless you install a 'mDNS client' on your Windows machine. One possible choice of a mDNS client for Windows is **Bonjour**. Look for instructions about installing Bonjour [here](https://support.apple.com/downloads/bonjour_for_windows).


## Step 5: Install Access Point Daemon

If you want to play with RoboToy in any place, including places were you don't have Wi-Fi signal, you should consider installing the software described in this step in order to make your Raspberry Pi work as an 'Access Point'. Please note that it's probably not a good idea to make each of your RoboToys works as an Access Point at the same time, since there would be a lot of interference among all the network broadcasts, thus decreasing the overall bandwidth considerably. You should elect one to be the 'Access Point' and the others to be just clients of it.

If you follow the instructions here, you may install and prepare all the software needed in each one of them, but decide not to 'start' the related service, making it easy to do so sometime later at your convenience. RoboToy is also ready to accept some additional configurations that make it easy to elect one of the robots as an 'Access Point' and make all the rest just follow it.
 
You may skip this step if don't want to bother about this at this time.

This step comprehends the following software:

* HOSTAPD
* DNSMASQ

Execute this in order to install the required software:

    $ sudo apt-get install hostapd dnsmasq

There are several ways to configure and use HOSTAPD. For example, you could follow these instructions:

[Using your Raspberry Pi 3 as a Wi-Fi Access Point](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/)

But it's not necessary to do this right now. We will leave it up to 'RoboToy' to change these configurations later as needed. RoboToy is capable of changing the configuration files used by HostAPD and DNSMasq, as well as changing other OS configurations (such as 'iptables' and networking). Usually it will happen automatically if you start RoboToy in some place where it's unable to find a known Wi-Fi network. All it needs is the required packages installed (hostapd and dnsmasq) and a couple of configuration settings related to 'auto.hostap' in RoboToy configuration file.


## Step 6: Install Serial Port Library

The simple '**Robotoy Alpha**' model requires an Arduino board in order to control the DC motors. Raspberry Pi will communicate with Arduino using USB. You may skip this step if you are building a modified version of **Robotoy Alpha** that controls the motor driver directly with Raspberry's GPIO or if you are using an entirely different robot setup.

Install the package 'librxtx-java' with:

    $ sudo apt-get install librxtx-java
    
This command will install some library files needed by the Java code used in RoboToy.


## Step 7: Enable SPI bus for RFID module

If you are using the RFID kit, you should enable the SPI bus in Raspberry Pi in order to use the RFID module.

Execute 'raspi-config'.

    $ sudo raspi-config
    
Use the arrows keys to move to the 'Advanced Options', then go to 'SPI Enable/Disable'. Select 'enable'. Confirm 'YES' to the prompt 'Would you like the SPI interface to be enabled?'.

After exiting and saving, it may ask to reboot.

Use a text editor with root privilege to edit the file **/boot/config.txt** 

Locate the line that says **dtparam=spi=on** and add this line just after that line:

    dtoverlay=spi-bcm2835

> Note: the 'bcm2835' name in the line above may change in future versions. In order to make sure you got the right name, try this command in shell before editing the 'config.txt' file:

    $ lsmod | grep spi_bcm*

The response should be something like this (the actual numbers may vary):

    spi_bcm2835      6678  0

Reboot.

    $ sudo reboot

Make sure the SPI bus is enabled by running this shell command:

    $ ls /dev/spi*

The response should be something like this (if the response is empty, there might be problem enabling SPI bus in previous steps).

    /dev/spidev0.0 /dev/spidev0.1


## Step 8: Install RoboToy

Finally it's time to install RoboToy. These instructions have already been included in 'README' file, but are repeated here for convenience.

In case you don't have 'git' installed yet, you can install it with:

    $ sudo apt-get install git

Download RoboToy source code from GITHub. From command line you can run this if you already have 'git' package installed:
 
    $ git clone https://github.com/gustavohbf/robotoy.git

After downloading, you should 'build' the binaries from the source. Just run this:
 
    $ chmod +x gradlew
    $ ./gradlew build

Note that RoboToy uses 'Gradle' to make it easy to install and download all of its compilation and runtime dependencies.
 	 
You must have an Internet connection for this process to complete. This can take a while since all required third-party libraries used by RoboToy will be downloaded automatically before building it. If you don't have 'gradle' installed yet, this script will take care of this.
 
After it completes, you should have the following alternative archives with the compiled binaries and its dependencies included (you only need one of these, preferably the 'tar.gz' one):
 
	./build/distributions/robotoy-1.0.zip			-> ZIP file
	./build/distributions/robotoy-1.0.tar.gz		-> TAR.GZ file

Please note the version number may be different from the example above.

> Proceed with the next instructions just after you have concluded the 'hardware part'. If you did not start it yet, pause this 'software section' for now and start working on the 'hardware part'. Then come back here after this.

Unpack and expand RoboToy binary package to your Raspberry '/usr/local' directory. It should be performed as root.
  
    $ sudo tar -zxvf robotoy-1.0.tar.gz -C /usr/local

This should create a directory called /usr/local/robotoy with the following contents:
 
	/usr/local/robotoy
		/bin/
			checkup.sh 	-> Script for checking system prerequisites
			RoboToy		-> *nix script file for starting RoboToy manually
			RoboToy.bat	-> Windows file, you may ignore this
			robotoy_service.sh -> Script in System-V style for running RoboToy as a service
		/conf/
			config.properties 	-> Several configurations about RoboToy
			logging.properties	-> Logging configurations
		/lib/
			RoboToy-1.0.jar		-> RoboToy Java library
			*.jar					-> Several third-party Java libraries

Change configurations as needed. Check the [[Configuration]] page for information about the configuration properties and command line options. The default configuration file is located at:
  
	/usr/local/robotoy/config.properties
  
  Before running RoboToy script you may want to run the 'checkup.sh' script located in 'bin' expanded directory.
  
<pre>
    /usr/local/robotoy/bin/checkup.sh
</pre>

  This script will check if your system satisfies all RoboToy requirements (e.g.: Java version, other packages, etc.). If any item is shown as 'FAIL', you should review the installation steps described in software installation page in RoboToy Wiki. 

Test if everything is ok by running RoboToy script as root.
  
    $ sudo /usr/local/robotoy/bin/RoboToy

There should be some messages displayed on console. 
The amount of messages displayed depends on the logging configuration done in 'logging.properties'.
  
Some output like this is considered normal:
  
	Robotoy Server
	Loading default config properties at /usr/local/robotoy/conf/config.properties
	Setting up Arduino as intermediate controller for the motor drive
	Starting serial communication with /dev/ttyUSB0, baud rate 115200, 8 data bits, 1 stopbits
	etc.
	Setting up Web server
	etc.

There should not be anything like this (look for phrases starting with 'Exception in thread' expressions):
  
	Exception in thread "main" java.lang.NullPointerException
        at org.guga.... etc

  The RGB led should be turned on. If it's not, there might be a problem with the service or with the hardware wiring.
  
  You should be able to connect to RoboToy using the following URL in any computer on the same network:
  
	http://robotoy.local

Refer to main README file and other Wiki pages for more instructions about running and troubleshooting 'RoboToy' service.
    