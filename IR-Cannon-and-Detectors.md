A RoboToy cannon has two LED's: one for infrared light and another for visible light. The IR LED is in charge of sending a message encoded in the form of pulse width modulated signal to another robot. The visible light LED will just mimic the same signal in a way we can see it, but won't be detected on the other robot.

<img src="https://gustavohbf.github.io/robotoy/images/cannon.jpg" width="512">

When you press the `fire` button on the game screen and see a laser visual effect followed by an explosion animation, there are lots of things happening behind the scene:

1. The `fire` button pressed on the game screen will send a message through Wi-Fi to the robot under control in order to start its **shoot** sequence.

  <img src="https://gustavohbf.github.io/robotoy/images/img7164.jpg" width="512">


2. The **shoot** sequence consists in a series of **high** and **low** levels on the pin wired to the IR led circuit. This pin is modulated with 38 kHz clock frequency (so actually it's switching even faster than the **high** and **low** levels encoded on the message). This sequence encodes the **message** being sent. The **message** consists of 4 bits corresponding to the firing robot unique sequence number, which in turn was given to the robot at the game startup (each robot in the game gets a number ranging from 1 up to 15). The following 4 bits in the message is just a **checksum** of the previous 4 bits. Each **bit** in the message is represented by a pair of **high** and **low** levels on the GPIO pin. The 1 bit is represented by a **high** level 420 µs long followed by **low** level 1420 µs long. The 0 bit is represented by a **high** level 420 µs long followed by **low** level 420 µs long. Each message is prepended by a **header** consisting in a **high** level 8000 µs long followed by a **low** level 5000 µs long. The message is terminated with a **high** level 420 µs long followed by an arbitrarily long **low** level (at least 5000 µs long). In order to increase the probability of being detected, the same **shoot** sequence is repeated 16 times.

3. Each robot has 4 IR detectors mounted on the turret (TSOP 4838), each one pointing to a different direction. Each IR detector has a light sensible diode, a preamplifier and a bandpass filter with a center frequency of 38 kHz. The **shoot** sequence fired by another robot (or even by itself) may be captured by one or more of these detectors. Each detector sends its readings to the GPIO. Different threads in RoboToy are triggered by signal variations at each detector. The pulse width of the incoming signal is parsed and compared to the expected pattern. When it acknowledges the **header** pattern of the incoming signal, it translates the rest of the message. Each pair of **high** and **low** levels is translated to the corresponding bit (actually they are inverted levels due to its internal logic). The **checksum** of the first 4 bits is calculated and compared to the following 4 bits in the message. If it doesn't match, it's discarded. Otherwise, it's kept for further consideration. Since the transmitter is sending 16 copies of the same message, it's possible the receiver will get more messages from the same **fire** event. The multiple copies of the same message in a small time interval are considered only once.

  <img src="https://gustavohbf.github.io/robotoy/images/piscope_ir_detect.png" width="512">

4. Once the incoming message is successfully translated by the receiver robot, it will process the 4-bits number encoded in the message. If it's the same unique number assigned to the receiver robot, it's discarded (it's possible the robot detected its own **shoot** sequence). If it's from another robot, it will decrease its own life points and will broadcast an acknowledge message through Wi-Fi informing the identifier of the shooting robot and also its own identifier.

5. All robots will get the acknowledge message from the receiver robot informing it was hit so that they can update their local game state replica. The shooting robot will also send to the controlling player a message telling that he successfully hit another robot. It will in turn render an explosion animation on the graphical interface. If it was a fatal hit (i.e. the other robot's life reached 0 points), it renders a different explosion animation. 

  <img src="https://gustavohbf.github.io/robotoy/images/img7170.jpg" width="512">

