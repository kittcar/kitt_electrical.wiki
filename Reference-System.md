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

The camera connects through mipi to the raspberry pi
The regulator produces 5v for use by the raspberry pi and the pwm controller.

