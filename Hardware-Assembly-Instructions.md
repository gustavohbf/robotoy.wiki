# The Hardware Part

This table presents all the hardware parts needed for assembling the **Robotoy Alpha** model. For your convenience there are also some prices shown based on search through some well-known marketplaces. Beware that these prices may vary a 

lot and may be outdated eventually.

<img src="https://gustavohbf.github.io/robotoy/images/img7125.jpg" width="256">

> Some parts were chosen considering lower price and high availability compared to other alternatives. Some smaller parts (with princes under $1 in this table) may have to be purchased in batch.
 
**RoboToy Alpha Parts (standard assembly set) for 1 robot**

|  | Description                  | Qty. per robot | Price<sub>1</sub>   $ | Specifications                 | 
|---:|------------------------------|---------------:|--------------:|-----------------------|
| 1| Raspberry Pi 3 'B'           |              1 |         38.38 |                       |
| 2| Camera Module v1.3 <sub>4</sub>           |              1 |          8.47 |  |
| 3| Adafruit Motor Driver Shield <sub>5</sub> |              1 |          2.26 | Up to 4 bi-directional DC motors with individual 8-bit speed selection. Uses 4 H-Bridges L293D chipset, 0.6A per bridge (1.2A peak), 4.5V to 25V. |
| 4| 4WD Car Chassis Kit ZK-4 <sub>6</sub>     |              1 |         16.95 | Each DC motor: 3V/5V/6V, working current: 100mA. Chassis size(cm):25.5 x 15 x 6.5. Package weight: 0.610 kg  |
| 5| PowerBank Pineng 10,000mAh with two USB ports   |              1 |         12.40 | Micro USB Input: 5V 2A. Two USB Outputs: 5V 1A and 5V 2.1A. Battery capacity: 10,000mAh. Size(cm): 14.0 x 6.2 x 2.3. Weight: 0.243 kg. |
| 6| USB Cable (powering motors)  |              1 |          1.07 | Type A Plug (male) to TTL (or cut one end off) |
| 7| USB Cable (powering RaspPi)  |              1 |          1.07 | Type A Plug (male) to Micro Type B plug (male) |
| 8| USB Cable (RaspPi/Arduino)   |              1 |          1.07 | Type A Plug (male) to Type B plug (male) |
| 9| 'L' angled USB connector     |              1 |          1.83 |                       |
|10| Arduino Uno R3 (DIP)         |              1 |          3.30 |                       |
|11| micro SD class 4 16 GB       |              1 |          4.13 |                       |
|12| Led IR TSAL6200              |              1 |          0.09 | 5mm IR Led. 1.35V. Max.current: 100mA. |
|13| Led Yellow 5mm High Brightness|              1 |          0.01 | 5mm Led. 1.9V - 2.1V. Max.current: 20mA. |
|14| Led RGB 5mm common anode     |              1 |           0.04| 5mm RGB Led with common anode. Red: 2V-2.2V, Green: 3V-3.2V, Blue: 3V-3.2V. Max.current: 20mA. |
|15| BC547 NPN Transistor         |              1 |           0.02| Ic: 100mA, Vceo: 45V, Vcbo: 50V, Vebo: 6V, DC current gain (class 'B' at 5V and 2mA): 200 - 450 |
|16| TSOP4838 IR Light Detector   |              4 |           0.40| Frequency: 38 kHz, Vcc: 2.5V-5.5V, Max.current: 5mA |
|17| Swivel ball caster           |              1 |           1.78| Size (mm): 29 x 20 x 48 |
|18| Dupont cables (male-female)<sub>3</sub>|             32 |           0.03|                       |
|19| Dupont cables (female-female)<sub>3</sub>|              1 |           0.03|                       |
|20| Mini breadboard (170 points)<sub>3</sub>|              1 |           0.5 |                       |
|21| 10 kOhms resistor<sub>2</sub>|              1 |           0.01|                       |
|22| 220 Ohms resistor<sub>2</sub>|              2 |           0.01|                       |
|23| 100 Ohms resistor<sub>2</sub>|              1 |           0.01|                       |
|24|  47 Ohms resistor<sub>2</sub>|              2 |           0.01|                       |
|25| screws+hex nuts M2.5 10mm    |              8 |           0.01|                       |
|26| screws+hex nuts M3 10mm      |              5 |           0.01|                       |
|27| angle brackets               |              3 |           0.33| metal angled (90deg), each leg about 3.5cm long, 2mm thick, holes about 7mm diameter |
|28| 3D printed turret (PLA FDM)  |              1 |           6.48|                       |
|29| spacer rings                 |              4 |           0.01|                       |
|  | **Total**                    |                |     **103.62**|                       |

<sub>1</sub> Unity prices in US$ taken after searching some common Internet market places. Shipping cost and taxes are not included.<BR>

<sub>2</sub> Usually one batch with several resistors of different values costs less than $ 2.00.<BR>

<sub>3</sub> This assembly is intended to be soldering free. If you are used to using solder you can change some of these parts for something else.<BR>

<sub>4</sub>This is the 1.3 version. A newer Camera Module version (r2) is already available and may be used instead.<BR>

<sub>5</sub>This is the first (old) model of Adafruit Motor Driver Shield. Note that this board is actually capable of controlling DC motors, servos and stepper motors, but in this project we are going to use only DC motors. This board 

was chosen due to its low price and high availability. A newer version (r2) is already available, but it requires different software for controlling it. You may try to use the newer version as long as you provide the required software 

changes on the Arduino sketch file (and also please colaborate sharing it here).<BR>

<sub>6</sub>You may try another kit with only two wheels and two DC motors. Actually this option has some disadvantages(check the section notes), but was chosen due to its low price.


**RoboToy Alpha Parts (lower cost variant)**

If you are looking for something cheaper you could change the following parts from the standard assembly set:

|  Change this                                 |  Into this       |  Price $  |   You save $  | Notes        |
|----------------------------------------------|------------------|----------:|--------------:|-------------:|
| Raspberry Pi 3 'B' (item number 1)           |Raspberry Pi Zero |       5.0*|        33.38* | Less CPU, less memory, fewer USB ports, requires an external Wi-Fi device through an external powered USB hub. You should use the newer 

version of Zero that includes a Camera Module connector. Also take note that the cable needed for the Camera Module with the Raspberry Zero model is different from that one used for the other Raspberry models. |
| Arduino Uno R3 (DIP) and USB (items 10 and 8)|more 8 dupont cables female-female |   0.24 |   4.13 | You also need to do a few extra configuration changes in RoboToy configuration file since Raspberry will be controlling the motor 

driver directly |

(*) The price of the additional Wi-Fi device and powered USB required for this option are not included here, but will probably cost less than what you save for going from Raspberry Pi 3 to Raspberry Pi Zero.


**RFID kit (optional)**

If you want to make it possible to use some kind of 'power-ups' during the gameplay, you should also purchase and mount the 'RFID' kit. Each kit comes with a RC522 13.56 MHz RFID reader, plus one standard RC522 empty card and one RC522 

key to be programmed.

|  | Description                  | Qty. per robot | Price<sub>1</sub>   $ |  
|---:|------------------------------|---------------:|--------------:|
| 1| RC522 RFID Module Kit (MFRC522)  |              1 |          2.90 |

You may purchase extra batches of 10 RFID tags (13.56 MHz) for something about $ 1.44 at some common Internet marketplaces. 


## Step 1: Wheels and motors

If you have purchased the chassis kit ZK-4 (item 4 on the list), remember to remove the plastic from both sides of each acrylic plate before mounting anything else. 

This kit usually includes four sets of wheels, motors and encoder discs. This means that you could assembly a 4 wheeled robot with one kit of these. RoboToy's software is ready to be used with either a 4 wheeled robot or a 2 wheeled 

robot. But it turns out that, at least in my own experiments, I found it difficult to make the robot turn around with all the 4 wheels mounted on this particular chassis kit. It could easily go forward and backwards but could barely turn 

around with the usual pivot spinning. The problem might be related to the inter axis distances. Anyway, I decided to replace the two frontal wheels (and their corresponding motors) for a dumb swivel ball caster (item 17 on the list). 

Doing so made the robot turn around much more easily. It's also important to note that the weight over the robot must be distributed in such a way that makes it looks balanced right above the rear wheeled axis. If you don't do this, the 

frontal swivel ball may impose significant drag to the rotating movement.

<img src="https://gustavohbf.github.io/robotoy/images/img6760.jpg" width="128">

This leaves you an option to make two robots out of one kit, since each one would have two sets of wheels, motors and encoder discs, plus one acrylic plate for each one. But you will eventually figures that the assembly is not rigid 

enough with just one acrylic plate. So you should either consider some other options or just leave the spare wheels for some other project you might have. 

Of course you could also try to 3d print your own chassis and make it work properly.

Anyway, if you are going along the basic standard idea, try to follow the instructions about mounting the wheels and motors over the chassis. 

You only need to mount the encoder discs if you mean to use it. In this case you will also need to purchase an additional infrared speed sensor module for each wheel (not included in the list) and do some changes to the program in order 

to use it. This is not covered here.

This is also the only part of overall assembly that will need some soldering. You should solder the provided wires to the terminals on each DC motor (there are two terminals on each motor). It doesn't matter by now which one is positive 

and which one is negative, but it would be a good idea to follow the same coloring convention throughout the motors.

If you decided to leave each robot with just 2 wheels, mount the swivel ball caster on the front part of chassis. There are several holes you can use. I found it easy to do this with the frontal long hole. You may use the M3 screws and 

hex nuts for fixing it. 


## Step 2: Arduino and Motor Driver Shield

In this section you will be assembling and configuring the Arduino and the recommended motor driver shield. The provided Arduino sketch should work with the first version of Adafruit's motor driver shield.

<img src="https://gustavohbf.github.io/robotoy/images/motorshield.jpg" width="128">

You may skip part of this step if you decided not to use Arduino in this project (i.e. following the lower cost variant). In this case you should wire Raspberry Pi's GPIO directly to the terminals of the motor driver shield. There is 

another section that explains how to do it. Even though you will have to connect motors and external power supply to the motor driver shield as explained here. 

Unless you decided not to use Arduino in this project, you may mount the Arduino board (item 10 on the list) using the same acrylic plate where you mounted the DC motors. I think a good spot for it is on the frontal part between where 

the two frontal motors were supposed to be.

If you decided to mount all of the four wheels on each robot, there won't be enough space for plugging the Arduino board on that same plate. In this case you will have to mount somewhere else on the other acrylic plate that goes above. 

Remember you will also need some extra space for the Raspberry board, for the turret mount and for the external battery. It may be necessary to include a spacer ring between the lower face of Arduino and the acrylic plate in order to 

keep it steady and safe.

> About which Arduino to use: I managed to do this with Arduino Uno r3 with the DIP packaged chip (not the SMD one). It may be possible to use other variations of Arduino and the provided software should work with some of them. But 

beware that it may not work well with some of them. 

Once you fixed the Arduino board using the M3 screws and hex nuts, you can plug the motor driver shield (item 3 on the list) above it. It should fit nicely over the Arduino headers.

**Important**: Remove the 'power jumper' located next to the external power headers since we are going to use external power supply for the motors.  

Connect the wires coming from the motors to the corresponding headers on the motor driver shield. There should be two wires for each motor. The motor driver shield mentioned on the list is capable of dealing with up to 4 DC motors at the 

same time and they are numbered M1, M2, M3 and M4 on the board. Depending on these numbers and the corresponding motor positions you may need to do some minor changes on the Arduino sketch file. The provided sketch file (file named 

**RoboToy.ino** in **arduino** folder of the source project) defines five variables like this:

	#define WHEELS  TWO_REAR
	
	#define REAR_LEFT   4
	#define REAR_RIGHT  3
	#define FRONT_LEFT  1
	#define FRONT_RIGHT 2

The first variable tells that we are going to control just two motors located behind the robot.

Each number on the following variables refers to the motor number used on the motor driver shield. So, out-of-the-box this sketch file tells that each robot will have just two rear motors and we are wiring the rear left motor with the 

driver number 4 (labelled M4 on the board) and the rear right motor with the driver number 3 (labelled M3 on the board).

You may edit this file using any text editor of your choice or preferably using the Arduino IDE that you can find [here](https://www.arduino.cc/en/Main/Software). 

If you decided to use four wheels, change the 'WHEELS' variable value from 'TWO_REAR' to 'FOUR'.

If you are using two wheels in front of the robot instead of behind it, change the 'WHEELS' variable value from 'TWO_REAR' to 'TWO_FRONT'.

If you wired the motors in some order different from that one exposed by the following variables, change these variables accordingly.

	#define REAR_LEFT   <number chosen for the rear left motor>
	#define REAR_RIGHT  <number chosen for the rear right motor>
	#define FRONT_LEFT  <number chosen for the front left motor>
	#define FRONT_RIGHT <number chosen for the front right motor>

Depending on the disposition of each pair of colored wires that goes into each motor, the rotation direction may be different from what is expected. Each motor is able to rotate in both directions and the motor driver is capable of 

delivering signals in one direction or another according to what is programmed to do. Later on we will be doing some tests in order to get everything turning to the expected direction. If it seems to be rotating to the wrong direction, 

you may exchange the colored motor's wire positions.

Now it's time to plug your external power source to the motor driver shield. You can either use batteries or mains. Keep note that these motors are not supposed to receive more than 6 VDC, so be careful. It's also important to note that 

the power supply must be able to provide at least 2 Amperes due to the motors and driver specifications. If you are using different motors or a different motor driver, you should check the corresponding datasheets. Preferably you should 

try to use the powerbank (item 5 on the list), or whatever you chose to power up the robot. In this case you need an USB cable with one end without a connector (i.e. with its internal four wires exposed on one end). Try to identify among 

the four internal wires the +5V and GND wires. Usually they are colored red and black respectively, but you should use a multimeter in order to make sure. Also note that the powercell should have been fully charged before using it 

(usually it take hours to fully charge a powercell with 10,000 mAh capacity). Moreover there is a button you must press in order to turn it on. Sometimes you will need to press it over again because it tends to power off automatically.

> Important: this time you can't mistake the pole sides when connecting it to the power header on the motor shield board. Connecting it the wrong way could harm permanently your board. There is a 'GND' printed on it telling which side is 

the negative pole (ground).

If you got it right, there is a LED on the motor driver shield that should be turned on whenever it's receiving external power. If it's not lit on, there might be some problem with the motor driver or with the power supply.

With some computer you might have, install the [Arduino IDE](https://www.arduino.cc/en/Main/Software), which usually includes the required USB drivers to be installed later.

> Note: depending on which type of Arduino you chose to work with, it may be necessary to search and install a different USB driver different from those included in Arduino IDE. Otherwise it will not be recognized properly once you 

connect it.

Plug your USB cable to Arduino and by this time plug the other side to the computer running Arduino IDE. Do the proper configuration needed in order to get it recognized by your computer. Check [this]

(https://www.arduino.cc/en/Guide/Windows) out if you are having trouble to get it working with Windows, or [this](https://www.arduino.cc/en/Guide/Linux) if you are using Linux.

Open the Arduino IDE software by running its executable file.

If everything is working as expected, you should be able to see the corresponding serial port of the connected Arduino under 'Tools' menu, 'Port' submenu. Select it.

Also select the correct Arduino type in 'Tools' menu, 'Board' submenu, according to the board you have.

Select 'File' menu, 'Open...' menu item, and then search in RoboToy source code project for the 'arduino' folder' and inside it look for a file named 'RoboToy.ino'. Open it.

If you did not change the aforementioned variables related to the motors layout yet, do it now using the source editor, or keep it unchanged if you are following the standard choices.

Select 'Sketch' menu, 'Upload' menu item in order to upload this source files and its dependencies to Arduino. It may take a while.

If there seems to be an error, check what is it. There should be no errors. Some very commons problems are related to the use of incorrect USB drivers for the Arduino board or incorrect serial port chosen.

If the upload finished successfully, it's time to do some testing to make sure we got the correct wirings so far.

Select 'Tools' menu, 'Serial Monitor' menu item.

Make sure the 'baudrate' field located on the bottom right corner of this window indicates the 115200 speed. Change if it needed. 

It should bring you a new window with some welcome messages generated by the program we just uploaded that is running on Arduino.

On the upper side of this window you can submit some messages using the serial communication. You will use it to issue some commands that are recognized by the program you just uploaded.

Firstly keep your robot in a safe position that prevents it from moving around. Usually it's a good idea to put it over some support in such a way its wheels do not touch anything.

Type this in the upper field of 'Serial Monitor' and press ENTER (note it's case sensitive, so everything should be typed in lowercase unless told differently):

	f

The wheels should start to spin all in the same direction in such a way that would make it move 'forward'. If any wheel is not spinning at all, check the wirings (maybe something got disconnected) and check if you provided the correct 

values for the aforementioned variables defined in the program.

Type this is order to make it stop spinning (and press ENTER). 

	s

If any wheel was spinning in the opposite direction, exchange its corresponding colored wire positions and repeat this test.

You can make it spin in reverse typing this and pressing ENTER:

	b

As before, type this is order to make it stop spinning (and press ENTER). 

	s

Now let's try to make it spin in opposing directions. Type this in order to make it turn right and press ENTER.

	r

This time the right side wheels should be spinning backwards and left side wheels should be spinning forward. If it's not, check the wire positions (maybe you got the sides swapped). Also note that you can change the variable numbers in 

the program in place of changing the wirings, but it requires you to upload the software again into Arduino. If you need to do some change, remember to stop it first by running the 's' command as demonstrated above.

Now let's try the other way. Type this in order to make it turn left and press ENTER.

	l

Now you should have the right side wheels spinning forward and the left side wheels spinning backwards.

> Note: in my experiments once I found an awkward behavior while trying these tests with a four wheeled layout using an Arduino board that had a SMD package chip. One of the four wheels refused to spin to one given direction and it 

happened always with the same wheel on the same commanded direction. I tried it with another Arduino board that also had a SMD package chip and the same problem happened again with the same wheel at the same direction. Afterwards I 

replaced the Arduino with another one that had a DIP package chip, keeping everything else the same as before. It turns out that this time it worked as expected! I don't know exactly what was going wrong with my SMD package chip 

Arduinos. Anyway, if something doesn't work as expected, consider replacing the Arduino board with some other version of it.


## Step 4: Raspberry Pi

If you didn't do it yet, format a micro SD card (item 11 on the list) and prepare it with NOOBS and Raspbian. You can use 'SDFormatter' tool for formating the SD card. Remember to turn on the 'Format Size Adjustment' option. Beware that 

any existing data on SD card will be lost. You can find the NOOBS installation file [here](https://www.raspberrypi.org/downloads/noobs/). It is an operating system installer, which means that you will be able to choose one out of a few 

options. After copying these files to the SD card pre-formatted, plug this in the Raspberry Pi and follow the instructions to install the 'Raspbian operating system'. If you have trouble, look at [here]

(https://www.raspberrypi.org/learning/noobs-install/).

With the SD card already plugged in Raspberry Pi, it's time to mount it over the acrylic plate.

Choose some place on the upper acrylic plate to mount your Raspberry Pi. Remember to leave some free space for the turret piece and also for the battery. I decided to mount mine on the front side, almost aligned with the Arduino board 

that was sitting on the lower acrylic plate. Use the M2.5 screws and hex nuts for fixing it. It may be necessary to include a spacer ring between the lower face of Raspberry and the acrylic plate in order to keep it steady and safe.

Through the next steps we are going to do some connections to the Raspberry's GPIO. The following table shows the standard assignments on Raspberry Pi 3 GPIO according to the RoboToy assembly chosen for the **Alpha** robot model. You may 

try a different connection layout as long as you change the corresponding properties defined in RoboToy configuration file accordingly.

> The following table shows the pin numbers according to three different numbering standards: Broadcom BCM (more common if you have been programming Raspberry with Python), physical numbering (as you count physically) and that other one 

defined by 'wiringPi' library (the one used in RoboToy configuration file). These pin positions match those ones on the Raspberry Pi 3 header as you look at it with USB connections pointing down. 

<img src="https://gustavohbf.github.io/robotoy/images/j8header.jpg" width="512">

|  Use in RoboToy | BCM | WiringPi | Physical | Physical | WiringPi | BCM |  Use in RoboToy |
|----------------:|----:|---------:|---------:|----------|----------|-----|-----------------|
| RGB Led (anode) | 3.3v| 3.3v Power |  1       |  2       | 5v Power | 5v  | TSOP + IR Led |
|                 | 2   |  8       |  3       |  4       | 5v Power | 5v  |                 |
|                 | 3   |  9       |  5       |  6       | Ground   | Gnd | Ground          |
|                 | 4   |  7       |  7       |  8       | 15       | 14  |                 |
| TSOP + IR Led   | Gnd | Ground   |  9       |  10      | 16       | 15  |                 |
|                 | 17  |  0       |  11      |  12      | 1        | 18  | IR LED (gun) <sub>1</sub>  |
| TSOP IR Detector| 27  |  2       |  13      |  14      | Ground   | Gnd |                 |
| TSOP IR Detector| 22  |  3       |  15      |  16      | 4        | 23  | TSOP IR Detector|
| RFID module <sub>3</sub> | 3.3v|  3.3v Power |  17      |  18      | 5        | 24  | TSOP IR Detector|
| RFID module <sub>3</sub> | 10  |  12      |  19      |  20      | Ground   | Gnd |                 |
| RFID module <sub>3</sub> |  9  |  13      |  21      |  22      | 6        | 25  | RFID module <sub>3</sub> |
| RFID module <sub>3</sub> | 11  |  14      |  23      |  24      | 10       | 8   | RFID module <sub>3</sub> |
| RFID module <sub>3</sub> | Gnd |  Ground  |  25      |  26      | 11       | 7   |                 |
|                 |  0  |  30      |  27      |  28      | 31       | 1   |                 |
|                 |  5  |  21      |  29      |  30      | Ground   | Gnd |                 |
|                 |  6  |  22      |  31      |  32      | 26       | 12  |                 |
|                 | 13  |  23      |  33      |  34      | Ground   | Gnd |                 |
|                 | 19  |  24      |  35      |  36      | 27       | 16  | RGB Led (red)<sub>2</sub> |
|                 | 26  |  25      |  37      |  38      | 28       | 20  | RGB Led (green)<sub>2</sub>|
|                 | Gnd |  Ground  |  39      |  40      | 29       | 21  | RGB Led (blue)<sub>2</sub>|

<sub>1</sub> The IR LED is not directly connected to the GPIO. It uses a transistor and some resistors in order to use higher current ratings. Check the electronic schematic for more information about this.<BR>


<sub>2</sub> The RGB leads are not directly connected to the GPIO. It uses some resistors in order to prevent it from burning out. Check the electronic schematic for more information about this. You may need to try different resistor 

values depending on your RGB led specification.

<sub>3</sub> The RFID circuitry is discussed in step 7. 

> Note: we use the GPIO pin 18 (number 1 conforming WiringPi standard) for the IR LED (RoboToy 'gun') due to the fact this is the only pin that supports hardware PWM. It is important for this implementation in order to provide the 38kHz 

carrier frequency for the IR signal.

> The four pins assigned to 'TSOP IR Detector' are configured as 'input' with the use of the internal 50kOhm 'pull down' resistor (see step 5 for explanation).

> The remaining pins are configured as 'output'.


## Step 4b: Raspberry Pi connection to motor driver

This step is optional and may only be used if you decided not to use Arduino in this project. In this case the motor driver shield will be controlled directly by Raspberry GPIO's.

Firstly note that the motor driver shield recommended in this project was supposed to be used with Arduino. It means that it's expecting control levels around 5 V. But it turns out that you can control it with the 3.3V output levels from 

the Raspberry's GPIO as well.

There will be a total of 8 wires coming from Raspberry to Arduino if you are assembling a two wheeled robot, or 10 wires if you are assembling a four wheeled robot.

Two wires (Vcc and GND) are going to provision power to the logic circuitry. 

Four of these wires are used for serial communication. In this way the program defines each motor's state.

Other wires are used for PWM (one for each motor). In this way the program defines the speed for each motor.

The table below shows what need to be connected to where. Unless you are assembling a four wheeled robot, you may omit the PWM wirings for those motors you are not going to use.

On the driver board almost all the wirings should go to the 'digital pin header' (with printed numbers going from 0 up to 13), except for one: the Vcc signal should go to the '5V' marked on the header on the other side.

<img src="https://gustavohbf.github.io/robotoy/images/img6939.jpg" width="128">


In the column corresponding to the Raspberry Pi's GPIO it's being shown numbers according three different common numbering standards. 'w' refers to 'wiringPi standard', 'bcm' refers to the 'BCM standard' and 'p' refers to physical 

numbering standard. You may choose to wire to different pins as long as you change the corresponding configuration parameters in RoboToy configuration file accordingly.

| Raspberry Pi pin number |  Motor driver pin position  |  Designation                              |
|-------------------------|-----------------------------|-------------------------------------------|
|w25 bcm26 p37            |D12                          | Latch signal                              |
|w24 bcm19 p35            |D4                           | Clock signal                              |
|w23 bcm13 p33            |D7                           | Enable signal                             |
|w22 bcm06 p31            |D8                           | Data signal                               |
|w21 bcm05 p29            |D11                          | Motor1 PWM                                |
|w14 bcm11 p23            |D3                           | Motor2 PWM                                |
|w13 bcm09 p21            |D5                           | Motor3 PWM                                |
|w12 bcm10 p19            |D6                           | Motor4 PWM                                |
|3v3 power p17            |5V                           | Power for the TTL level circuitry         |
|Ground    p25            |Gnd                          | Ground for the TTL level circuitry        |


## Step 5: Turret

<img src="https://gustavohbf.github.io/robotoy/images/img7121.jpg" width="128">

The 'turret' comprehends the optical components of a Robotoy. It includes the following parts:

* 1 RGB led (common anode)
* 4 TSOP IR detectors (TSOP4838)
* 1 IR led (TSAL6200)
* 1 visible light led (e.g. yellow light with high brightness)
* resistors and transistor
* camera

> Note: you may use a different type of RGB led for this project (one that uses a common cathode). In this case you should change RoboToy configuration file accordingly (look for a property named 'rgb.common'). It's also possible to use 

other types of TSOP IR detectors and IR leds, but beware it may require a different circuitry due to different specifications.

The electrical circuitry is displayed on the 'design/sketch' folder of the source project. The original file was created with [Fritzing](http://fritzing.org/) in two different versions: 'RoboToy.fzz' (if you are soldering components) and 

'RoboToy_bb.fzz' (if you are using a breadboard). If you can't open Fritzing files, there are some pictures exported from it. The file 'RoboToy_Schematic.png' presents the schematic diagram, the file RoboToy_bb.png presents a 'breadboard 

view' and the file 'RoboToy_solder.png' presents another version of it with no breadboard.

> Note: this sketch file presents 10kOhms pull up resistors for each TSOP IR detector. Since Raspberry Pi already implements 'pull up' and 'pull down' resistors inside its GPIO, you may omit these resistors and also omit the 

corresponding wirings to the 3v3 pin. The current RoboToy project is implemented this way.

You could try to mount everything over a breadboard as a quick fix in order to test everything before making something more elaborate. Or you can go straight ahead and build something that looks nicer to hold all these components 

together.

> Note: the TSOP used here have a internal 30kOhm resistor between their 'OUT' terminal and 'Vs' terminal (according to the TSOP4838 datasheet). Raspberry's GPIO should not get an input with 5V level because it's supposed to be working 

within the 0v - 3.3V interval. On the other hand, I could not make my TSOP work with a supply Vs of just 3.3V. I needed to provide it a supply Vs of 5V. So, in order to provide the needed 5V for making it work and be safe regarding to 

GPIO's 3.3V limit, I decided to use the internal 50kOhm 'pull down' resistors of Raspberry in my GPIO input configuration. Doing this way I would have a simple voltage divider using the internal TSOP's resistor (30k) and the internal 

GPIO's resistor (50k), making GPIO read something within the 0 - 3.3v range. You may try something else if you have a TSOP with different specification. In case you do something different, you may have to change the 

'ir.pinDetector.resistor' property in RoboToy configuration file.

For the sake of this project there is already a 'turret model' that you may choose to use. It's a model to be used in a '3d printer'. This model is located in the 'design/3dprint/turret' folder of the source project. There are different 

file formats for different printing needs. You only need to choose one of these. Check the README file in the model's folder for more instructions about this 3d model. <img src="https://gustavohbf.github.io/robotoy/images/img7099.jpg" 

width="128" align="right">

If you don't own one 3d printer, you can find somewhere else to print. There are some places on Internet where you pay for printing a model you want. Since this particular model is very simple and small, it should not be too expensive 

(about $6 according to [3D Printing Price Check](http://3dprintingpricecheck.com/)). 

> Tip: don't glue all the turret parts beforehand. It would make it harder to assemble its internal parts later. It's recommended that you first finish inserting its internal components and doing all the wirings according to the 

following instructions.

If you chose to use the turret 3d model, check the little dots on the 'head' part of it. You should be able to insert the four leads of the RGB led through the four dots in the middle. Take care while doing so. You must keep them 

separated from each other. 

Alongside the borders you will see four three dots markings. Carefully plug the four TSOP IR detectors on each one of them. The bump should be facing outwards. <img src="https://gustavohbf.github.io/robotoy/images/img7100.jpg" 

width="128" align="right">

If you have good soldering skills, you should try to solder one wire to each lead inside the turret. But it may be a hard task for someone not that skilled (you could burn the 3d printed parts or something else). 

An easier approach would be connecting each lead to a dupont cable and sticking it together with small pieces of insulating tape. Just be careful to keep all leads separated from each other. You could use a female-to-female cable on the 

longer lead of RGB led (the 'common anode') and a male-to-female cable for everything else. The common anode of RGB led can be wired directly to the Raspberry Pi 3V3 and the rest may be wired to a breadboard. It's a good idea to choose 

different colors for each part. <img src="https://gustavohbf.github.io/robotoy/images/img7110.jpg" width="128" align="right">

The table below shows a suggestion of colors. Depending on the electronic components you used, refer to the corresponding datasheet for the correct pin position. 

| Component              | Pin              | Cable color       |
|------------------------|------------------|-------------------|
| RGB led                | red              | red               |
| RGB led                | common anode     | gray              |
| RGB led                | green            | green             |
| RGB led                | blue             | blue              |
| TSOP IR detector       | GND              | black             |
| TSOP IR detector       | data             | yellow            |
| TSOP IR detector       | 5V               | orange            |

Now it's time for assembling the 'cannon' part.

Join two wires to the IR LED and another two to the visible light LED. Again choose proper colors for these wires in order to distinguish the 'anode' lead from the 'cathode' lead. Whatever colors you choose for one LED, do the same for 

the other.

Insert these LEDs through the turret's cannons.

The Raspberry Camera is just about the right size to fit inside the turret 'head'. The square hole is the same size of the camera lens. You can hold it into the turret piece making room for the wires of the cannon's LEDs just above it. 

> Note that the frontal TSOP leads will be very close to the camera module, probably touching it, so it's important to make a good isolation between them, otherwise you risk ruining your camera module!

After mounting the turret and gluing all the 3d parts together (take care not to glue the camera module as well), you can fix the turret's base over the upper acrylic plate. A good place would be the central part of it, just were the 

holes from the base aligns to those on the chassis. Use the M2.5 screws and hex nuts. The turret should be firmly attached to the chassis.

You may do all the required connections for this circuitry on a breadboard sitting next to it. Just follow the sketch. If you pick different pins on the GPIO, you will have to change some parameters in the RoboToy configuration files 

accordingly. <img src="https://gustavohbf.github.io/robotoy/images/img7112.jpg" width="128" align="right">

Finally, connect the Camera Module flat cable into the CSI on Raspberry Pi. It should pass through the turret's 'neck'. Take care to connect it in the proper way (it won't work in the opposite way).


## Step 6: Battery

<img src="https://gustavohbf.github.io/robotoy/images/powercell.jpg" width="128">

There are several options for powering up Raspberry, Arduino and anything else. Here in this project we are using a 'powerbank' with USB connection just like we would do in order to power up smartphones and tablets. The battery suggested 

(item 5 on the list) have two USB ports for charging two different devices at the same time. In this case we are going to use one for powering up the motors and the other for powering up Raspberry. Note that one of these USB ports has a 

higher current rating (hopefully something like 2A or higher). We will use this for powering the motors. The other one (something about 1A) will be used to power up Raspberry.

The battery is the heaviest part of the robot, so you have to consider carefully where to mount it.

If you have mounted a two wheeled robot, then you should try to make the center of mass lying somewhere on the imaginary line between the two motors. Doing so will make your robot rotate nicely. In this case, if you have followed all the 

suggestions made in this page with most of the parts mounted on the frontal part of the chassis, the battery should be mounted behind the robot, a few inches behind the rear motors. <img 

src="https://gustavohbf.github.io/robotoy/images/img7030.jpg" width="128" align="right">

If you have mounted a four wheeled robot, then you should try to keep the battery somewhere more central. 

<img src="https://gustavohbf.github.io/robotoy/images/img7023.jpg" width="128" align="left"> Use the remaining parts you have in order to keep the battery fixed. Remember that you should keep everything steady when you robot moves. A 

quick and dirty hint is to use the battery casing itself (i.e. the package where it was lying when you purchased it). Hopefully you haven't thrown it away. Doing some cuts it's possible to make room for USB connectors above. This casing 

may be attached to the rear part of the upper chassis by using three angle brackets (two for holding the casing attached to the chassis and one for holding the battery inside the casing). 


## Step 7: RFID module

In case you have a kit with RFID module and some tags (cards), it may be used by RoboToy to make the game more interesting. The RFID module should be attached to the lower part of chassis, next to where you attached the Arduino board, 

making it close to the floor (about 2 cm away).

In this model we are using the RFID module MFRC522 (frequency 13.56 MHz). The RFID card frequency must match the module's frequency. It doesn't matter what is recorded in each RFID card since the game only uses the UID of each card.

RoboToy will communicate with the RFID module through SPI bus. So take note to enable it during the software setup steps.

These are the suggested pin connections between Raspberry Pi GPIO and the MFRC522 module. You may choose different pins for 'RST' and 'SDA' as long as you remember to change the configuration properties accordingly (they are called 

'rfid.pinReset' and 'rfid.cs' respectively). The default configuration will consider the numbers provided below.

| Raspberry Pi pin number |  MFRC522 pin position       |  Designation                              |
|-------------------------|-----------------------------|-------------------------------------------|
|w10 bcm08 p24            |SDA                          | SPI Channel                               |
|w14 bcm11 p23            |SCK                          | SPI Clock                                 |
|w12 bcm10 p19            |MOSI                         | SPI MOSI (Master Out)                     |
|w13 bcm09 p21            |MISO                         | SPI MISO (Master In)                      |
|none                     |IRQ                          | IRQ (not used)                            |
|p25                      |GND                          | Ground                                    |
|w06 bcm25 p22            |RST                          | Not Reset and Power-down                  |
|p17                      |3.3V                         | 3.3V                                      |



## Step 8: Final connections

You are almost done.

Attaches the six cylinder screw columns over the lower plate (were lies the Arduino board and all the motors). Use three on each side of the chassis. 

Take a USB cable to connect to the Arduino board mounted on the lower plate and pass it over the small round hole on the upper plate.

Attaches the upper plate over the lower plate using six screws with the six separating cylinders.

Plug the USB cable coming from the Arduino into one of the USB ports of Raspberry. Use the 'L' angled USB connector as needed.

Plug the USB cable connected to the 'external power' connection of the motor driver to the 2A USB port on the battery.

Plug the USB cable to the micro USB power port on Raspberry Pi and the other end to the other USB port on the battery.

Turn on the battery and hopefully everything will turn on nicely.
