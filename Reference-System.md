The electrical system for the reference car has been modified due to part availability.
The original system can be seen [here](http://docs.donkeycar.com/guide/build_hardware/).

Documentation on the mechanical system can be found [here](https://github.com/kittcar/kitt_mechanical/wiki/Reference-System).

Modifications to the original electrical design were done to accommodate the new chassis.
The original magnet chassis allowed the pwm controller to plug into the car's electrical system for control.
With the ruckus, the rc, voltage regulation, and motor controller were integrated. This did not allow interface to the pwm controller. The original ruckus controller was removed and a voltage regulator and motor controller were added.

# Components
- [Chassis](https://www.amazon.com/dp/B019KGPRH0/ref=psdc_166587011_t2_B00VR5I1DA)
- [Raspberry Pi 3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
- [Wide Angle Camera](https://www.amazon.com/gp/product/B00N1YJKFS)
- [PWM Controller](https://www.amazon.com/gp/product/B014KTSMLA)
- [D24V150F5 Voltage Regulator](https://www.pololu.com/product/2881)
- [VNH5019 Motor Driver](https://www.pololu.com/product/1451)
- [3S 5.2 Ah Lipo Battery](https://hobbyking.com/en_us/multistar-high-capacity-3s-5200mah-multi-rotor-lipo-pack.html)

# Block Diagram
![electrical block diagram](https://s3-us-west-1.amazonaws.com/kittcar-public-general-assets/electrical_diagram_14APR18.png)

Battery connects to regulator and motor driver.  
The camera connects through mipi to the raspberry pi.  
The regulator produces 5v for use by the raspberry pi and the pwm controller.  
Raspberry pi connects to pwm controller via i2c.  
PWM controller provides 5v power to steering servo. It commands steering angle using [rc style pwm signal](https://en.wikipedia.org/wiki/Servo_control).  
PWM controller commands vehicle throttle by communicating to the motor controller using [duty cycle style pwm](https://en.wikipedia.org/wiki/Duty_cycle). Motor direction is permanently set by connecting direction io to 5v and gnd.  

# Reference Images
<a href="images/components_sidebyside.jpg">
<img src="images/components_sidebyside.jpg" width="300"/>
</a>
![components](https://s3-us-west-1.amazonaws.com/kittcar-public-general-assets/sidebyside.jpg)
The major components. Battery is missing.

![camera and connector](https://s3-us-west-1.amazonaws.com/kittcar-public-general-assets/camera_pi.jpg)
Camera connected to raspberry pi 3. Camera connector on the pi3 in in the front, not the back.

![main electrical closeup](https://s3-us-west-1.amazonaws.com/kittcar-public-general-assets/top.jpg)
Close up of some of the wiring.
