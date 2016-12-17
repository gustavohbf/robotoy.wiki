There are many aspects of RoboToy that you may change by editing some properties in a configuration file. In order for any changes to take effect you have to restart RoboToy service.
The default configuration file is located at **/usr/local/robotoy/conf/config.properties** file. 

## Alternative configuration files

Usually you will edit the default configuration file directly. There is no need to create an additional configuration file. But, in case you want to, you may provide an alternative configuration file through the command line option **-config**. The example below show how to start a RoboToy process with an alternative configuration file named **config.alt.properties** supposedly located at **/usr/local/robotoy/conf** directory.

    $ sudo /usr/local/robotoy/bin/RoboToy -config /usr/local/robotoy/conf/config.alt.properties

Note that this command will start a new RoboToy process. If you have already started a RoboToy process earlier, you need to kill the previous process first.

If you want to use the alternative configuration file every time the RoboToy service is started, change the script file located at **/etc/init.d/robotoy**.

    $ sudo vi /etc/init.d/robotoy

Locate a line in the beginning of file that starts with `ARGUMENTS=`. You should include the command line arguments between the double quotes. For example, the following line will tell RoboToy to use the configuration file **config.alt.properties**.

    ARGUMENTS="-config /usr/local/robotoy/conf/config.alt.properties"

After doing changes to the startup script, you have to use the command below to reload the `systemd` process.

    $ sudo systemctl daemon-reload

Then restart the running service.

    $ sudo service robotoy restart

## Configuration properties

The following sessions describes each configuration property. For easy access these properties are listed here in different groups according to their purposes in the application.

### General purpose

| Property | Description | Default Value |
|----------|-------------|---------------|
| playmode | Defines the playing mode for the game. May be either *multiplayer* or *standalone*. In *multiplayer* it's possible to join other players. In *standalone* you will be limited to driving one robot without interaction to other robots (usually for debugging purpose). | multiplayer |

### Server related

| Property | Description | Default Value |
|----------|-------------|---------------|
| server.option | Defines the server listener implementation to be used. May be either *web* or *socket*. Use *web* in order to start an embedded web application that will respond to HTTP requests and also provide web-sockets communication. Use *socket* if you want to use plain raw sockets for limited communication (usually for debugging purpose with some external client application). | web |
| server.port | Defines the port number to be used by the server listener. Note: the configuration file provided in the current deploy version preset it to 80. | 8080 |
| server.secure.port | Defines the secure port number to be used with SSL as long as the server.option is set to *web*. Use 0 to disable the use of SSL. Note: the configuration file provided in the current deploy version preset it to 443. | 0 |
| camera.port | Port number used for streaming Raspberry Pi Camera. Must match the same number configured in UV4L. | 8080 |
| server.redirect | Redirects HTTP requests to the proper JSP URL according to the current game stage. This behavior prevents access to other JSP pages not expected for the current game stage. Expects boolean values. | true |
| client.redirect | Redirects error messages collected in client HTTP browser to be displayed in server LOG file. Expects boolean values. | true |
| server.statistics | Calculates some server side statistics. For example, counts the number of infrared 'beams' detected during gameplay. Useful for debugging purpose. May affect performance a little bit. Note: the configuration file provided in the current deploy version preset it to true. | false |
| admin.user | User name for administrator of this robot. If the user enters this name at the game login page, he will be redirected to special pages for administrative purposes. If you set this option to empty, there will be no admin users. | admin |



### Motor control

| Property | Description | Default Value |
|----------|-------------|---------------|
| motor.control | Defines how to control the motor drivers. May be either *raspberry*, *arduino* or *none*. Use *raspberry* if the motor driver is directly connected to the Raspberry GPIO pins. Use *arduino* if the motor driver is connected to Arduino, which in turn communicates with Raspberry through serial communication. Use *none* if there are no motors to drive. | arduino |
| motor.baudRate | If *motor.control=arduino*, set the baudrate used in serial communication port. | 115200 |
| motor.dataBits | If *motor.control=arduino*, set the number of data bits used in serial communication. | 8 |
| motor.stopBits | If *motor.control=arduino*, set the number of stop bits used in serial communication. | 1 |
| motor.parity | If *motor.control=arduino*, set the parity used in serial communication (0=NONE, 1=ODD, 2=EVEN, 3=MARK, 4=SPACE) | 0 |
| motor.pwmType  | If *motor.control=raspberry*, set the PWM type. May be either SINGLE_HARDWARE_PWM (one PIN generates PWM via hardware for all motors), SINGLE_SOFTWARE_PWM (one PIN generates PWM via software for all motors), ALL_SOFTWARE_PWM (different pins generating PWM via software for each motor), SINGLE_STEADY (one steady signal for all motors) or ALL_STEADY (different pins generating steady signal for each motor). | SINGLE_SOFTWARE_PWM |
| motor.wheels  | If *motor.control=raspberry*, set the number of motorized wheels and their positions. May be either TWO_REAR, TWO_FRONT or FOUR | FOUR |
| motor.pinMotorLatch  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for LATCH signal | 25 |
| motor.pinMotorClock  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for CLOCK signal | 24 |
| motor.pinMotorEnable  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for ENABLE signal | 23 |
| motor.pinMotorData  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for DATA signal | 22 |
| motor.pinPWM1  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for PWM1 signal | 21 |
| motor.pinPWM2  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for PWM2 signal | 14 |
| motor.pinPWM3  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for PWM3 signal | 13 |
| motor.pinPWM4  | If *motor.control=raspberry*, set the GPIO pin number (according to the *wiringPi* numbering convention) for PWM4 signal | 12 |
| motor.frontRight  | If *motor.control=raspberry*, set the motor driver number for front right wheel | 1 |
| motor.frontLeft  | If *motor.control=raspberry*, set the motor driver number for front left wheel | 2 |
| motor.rearRight  | If *motor.control=raspberry*, set the motor driver number for rear right wheel | 4 |
| motor.rearLeft  | If *motor.control=raspberry*, set the motor driver number for rear left wheel | 3 |
| motor.reversedMotorsDirection  | If *motor.control=raspberry*, tells if spin direction should be reversed on all wheels | false |



### Access Point
| Property | Description | Default Value |
|----------|-------------|---------------|
| auto.hostap | Turns Raspberry Pi into an Access Point automatically if it detects no WiFi network available during this application startup. Note: the configuration file provided in the current deploy version preset it to true. | false |
| auto.hostap.password | If *auto.hostap* is set to *true*, this configuration option may be used to assign a password once it starts to work as an *access point*. Note: it won't become an *access point* if a pre-configured WiFi network is available and currently in use. | robotoy1sFun |
| auto.hostap.ssid | If *auto.hostap* is set to *true*, this configuration option may be used to choose a SSID to be used once it starts to work as an *access point*. The character '#', if present, will be replaced by the corresponding hexadecimal digit of MAC Address of the local WiFi device interface. For example, the SSID name 'RoboToy##' will be replaced by 'RoboToy' plus the last two hexa-decimal digits of its MAC Address. Note: it won't become an *access point* if a pre-configured WiFi network is available and currently in use. | RoboToy#### |


### Infrared circuitry

| Property | Description | Default Value |
|----------|-------------|---------------|
| ir.pinEmitter | Pin number (according to the *wiringPi* numbering convention) to be used by cannon's IR LED. | 1 |
| ir.pinDetectors | Pin numbers (according to the *wiringPi* numbering convention) to be used by IR Detectors. You may inform multiple numbers comma-separated, one for each detector. | 2,3,4,5 |
| ir.pinDetector.resistor | Pin internal resistance configured for each IR LED Detector. May be one of the following values: *down* (use internal pull-down resistor), *up* (use internal pull-up resistor) or *off* (does not use internal pull-up or pull-down resistor) | down |


### RGB led

| Property | Description | Default Value |
|----------|-------------|---------------|
| rgb.pinRed | Pin number for RED component of RGB LED (according to the *wiringPi* numbering convention) | 27 |
| rgb.pinGreen | Pin number for GREEN component of RGB LED (according to the *wiringPi* numbering convention) | 28 |
| rgb.pinBlue | Pin number for BLUE component of RGB LED (according to the *wiringPi* numbering convention) | 29 |
| rgb.common | Type of RGB LED. May be *anode* for common anode, *cathode* for common cathode | anode |


### RFID circuitry

| Property | Description | Default Value |
|----------|-------------|---------------|
| rfid.pinReset | Pin number (according to the *wiringPi* numbering convention) to be used by the MFRC522 'not reset and power down' signal. Note: the configuration file provided in the current deploy version preset it to 6. | none |
| rfid.cs | SPI channel selector for MFRC522. Use 0 for CS0 or 1 for CS1. | 0 |



## Additional command line options

Some of the properties provided in the configuration file may be overridden by command line options. Command line options always take precedence over configuration file properties. The table below shows the command line options and what are the corresponding configuration file properties. The curly brackets are not to be typed.

| Command line option | Description | Corresponding configuration file property | 
|---------------------|-------------|-------------------------------------------|
| -web | Start a websocket server with embedded web application. | server.option=web |
| -socket | Start a raw socket server without embedded web application. | server.option=socket |
| -control {arduino or raspberry or none} | Set the control option for motor driver. | motor.control={option} |
| -stage {play or summary} | Put the initial game stage into the provided option. | *no equivalent* |
| -port {number} | Server port number | server.port={number} |
| -dontredirect | Do not redirects HTTP requests to the proper JSP page. | server.redirect=false |
| -dontredirecterrors | Do not redirect error messages in client HTTP browser to server. | client.redirect=false |
| -nostats | Do not calculate server side statistics | server.statistics=false |
| -stats | Calculate server side statistics | server.statistics=true |
| -auto_ap | Turns RaspberryPi into an Access Point automatically in the absence of a known WiFi network. | auto.hostap=true |
| -no_gpio | Disables use of GPIO by this application | *no equivalent* |
| -console | Start a interactive console along with the server process. | *no equivalent* |

For example, the following command line will start a RoboToy process without motor controls, no HTTP redirection, no error message redirection on client side and starting with a interactive console for debugging purpose:

    $ sudo /usr/local/robotoy/bin/RoboToy -dummy -dontredirect -console -dontredirecterrors

