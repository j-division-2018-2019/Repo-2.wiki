
# Need Statement
There is a need of a smart machine which can move on rope and can carry some payload.
# Introduction to the project 
Rope walking robot is  type of mobile robot. However, the medium that rope walking robot used to move is
not the floor, it is along a rope which the robot clings on to, and can carry some payload.

 This rope climbing robot can be applied in a few areas like pick-and-load operation in a factory and rescue
operation where the robot can be used to transport casualties. 

# Some existing solutions to our project 

**1.Menagerie of rope-climbing robots.**

![screenshot 28](https://user-images.githubusercontent.com/47129079/52404135-4e8da700-2aee-11e9-9631-3537279857b4.png)

![screenshot 32](https://user-images.githubusercontent.com/47129079/52404439-03c05f00-2aef-11e9-9cdc-fcfb19a58d80.png)

![screenshot 29](https://user-images.githubusercontent.com/47129079/52411649-8acb0280-2b02-11e9-9be2-dfb02e95707d.png)



[Video for the model.](https://www.youtube.com/watch?v=pgtKwCLNf2Y)


**2.Piston mechanism based rope climbing robot**
 
 This rope climbing robot’s base frame is a box-shaped compartment made from perspex. Other
components and links are attached around the compartment to stabilize and lower its center of gravity to reduce the risk of flipping while in motion. Besides functioning as the base frame, the compartment is also for storage purpose and can be
modified to fit with other applications such as gripper for pick-and-load operation.. Other than the 2 servo motors used for controlling the climbing direction, an additional 1 unit of servo motor is used to control the opening and closing of the compartment.

 **Piston Mechanism**

 The piston mechanism consists of crank, connecting rod and end bar. A DC motor is connected with
the crank to rotate it. When the crank is rotated, angular motion of the crank is converted into linear motion of the end barand input torque from the DC motor is transformed into linear force on the robot. In order for the linear motion to succeed,the end bar is attached to a slider, as shown so that the slider will guides the end to move in linear direction. Then,with the help from the 2 clampers, the linear motion will be used to climb the rope. 

**Components**

1. Micro controller PIC16F877A
2. Sensors
3. DC Motors
4. Servo Motors
5. Battery
6. Switches, Wires, Screws
7. Motor Clamps
8. Thin metal rods

![screenshot 6](https://user-images.githubusercontent.com/47129079/52411865-22c8ec00-2b03-11e9-8798-79a928148b21.png)

[Source Link.](https://www.sciencedirect.com/science/article/pii/S1877705812026100.)

[Video for the model.](https://www.youtube.com/watch?v=BImzhz3UmAc)



**3.Biped robot walking on tight rope.**

![screenshot 24](https://user-images.githubusercontent.com/47129079/52404613-6fa2c780-2aef-11e9-9f8a-1c9130e709df.png) 

![screenshot 26](https://user-images.githubusercontent.com/47129079/52404616-72052180-2aef-11e9-824f-afc8842965b2.png)


[Video for the model.](https://www.youtube.com/watch?v=P5j619mdesM)


**4.Rope Walking Robot using a 360 degree rotational servo motor**

**Components Used**- Scrap pvc pipes, Bicycle spokes,360 degree rotational servo motor.

 ![screenshot 22](https://user-images.githubusercontent.com/47129079/52404900-1edf9e80-2af0-11e9-8185-abb8a019b145.png)

[Video for the model.](https://www.youtube.com/watch?v=t71fKz9pRvA)



**5.Tightrope walking Robot**

![screenshot 12](https://user-images.githubusercontent.com/47129079/52411594-5bb49100-2b02-11e9-9590-73a7f9582737.png)

[Video for the model.](https://www.youtube.com/watch?v=PF0xp5LmTiU)



**6.Rope Walker Robot**

**Components**-Rectangular frame,Dcmotors,microcontroller,sensor,wheels.

![screenshot 20](https://user-images.githubusercontent.com/47129079/52411857-1f356500-2b03-11e9-90da-e8b68335e7b2.png)



[Video for the model.](https://www.youtube.com/watch?v=2_zgnF4Ib2Y)

# Components Required
**1. Servo motor:**
Working principle - Servo motor works on PWM (Pulse width modulation) principle, means its angle of rotation is controlled by the duration of applied pulse to its Control PIN.

**2.Arduino mega 2560:**

![](https://camo.githubusercontent.com/44de5680aef0b2f522f428beb9ffd019cc8340f3/68747470733a2f2f696d616765732d6e612e73736c2d696d616765732d616d617a6f6e2e636f6d2f696d616765732f492f35315a6e2532423147706d6e4c2e6a7067)

It is a microcontroller board based on the ATmega2560 (datasheet). It has 54 digital input/output pins (of which 14 can be used as PWM outputs), 16 analog inputs, 4 UARTs (hardware serial ports), a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button.

**3.Gears: **Working principle - Gears almost always produce a change in torque, creating a mechanical advantage, through their gear ratio, and thus may be considered a simple machine. The teeth on the two meshing gears all have the same shape. Two or more meshing gears, working in a sequence, are called a gear train or a transmission.

**4.Ir sensors**

![](https://camo.githubusercontent.com/00a2c1cbb7f33d3c35a272a8c7ed558f70dae2ba/68747470733a2f2f64336238686b316f3432657630382e636c6f756466726f6e742e6e65742f77702d636f6e74656e742f75706c6f6164732f323031382f30372f69722d73656e736f722e6a7067)

Working principle - An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings. An IR sensor can measure the heat of an object as well as detects the motion. These types of sensors measures only infrared radiation,rather than emitting it that is called as a passive IR sensor.

**5.Potentiometer**

 Working principle - The principle of the potentiometer is that: For a wire having uniform area of cross section and uniform composition, the potential drop is directly proportional to the length of wire. The above principle is valid when potentiometer is used in comparing the EMF of two cells.

**6.Stepper motor**

Working principle - Working of Permanent Magnet Stepper Motor. The operation of this motor works on the principle that unlike poles attract each other and like poles repel each other. When the stator windings are excited with a DC supply, it produces magnetic flux and establishes the North and South poles.

**7.Jumper wires:**  

![](https://camo.githubusercontent.com/6a10959e660acaab84fafeba3347c51d83b90036/68747470733a2f2f696d672e647863646e2e636f6d2f70726f64756374696d616765732f736b755f3134363933355f312e6a7067)

Jumper wires are simply wires that have connector pins at each end, allowing them to be used to connect two points to each other without soldering. Jumper wires are typically used with breadboards and other prototyping tools in order to make it easy to change a circuit as needed.

**8.Adapter**

Working: AC adaptor works by having a transformer, a rectifying circuit and a capacitor to filter the signal. Input AC signal directly enters in the primary coil of the transformer. Transformer steps down the input AC voltage and gives low AC voltage as output from the secondary coils.

**9.7805 Ic:**

![](https://camo.githubusercontent.com/cc9e458ccd71cd1b0d110702225fa4baa6053b6e/68747470733a2f2f342e696d696d672e636f6d2f64617461342f45512f4c522f4d592d32333636393530342f373830352d69632d323530783235302e6a7067)

 7805 IC, a member of 78xx series of fixed linear voltage regulators used to maintain such fluctuations, is a popular voltage regulator integrated circuit (IC). The xx in 78xx indicates the output voltage it provides. 7805 IC provides +5 volts regulated power supply with provisions to add a heat sink.

**10.LED**

Working Principle: A light-emitting diode is a two-lead semiconductor light source. It is a p–n junction diode that emits light when activated. When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons.

**11.Channel Relay:**

Working principle - A relay is an electromagnetic switch that is used to turn on and turn off a circuit by a low power signal, or where several circuits must be controlled by one signal. ... The switching mechanism is carried out with the help of the electromagnet. There are also other operating principles for its working.

**12.Breadboards:** 

Working principle - Breadboards are designed to work with through-hole electronic components. These components have long metal leads that are designed to be inserted through holes in a printed circuit board (PCB) that are plated with a thin copper coating, which allows the components' leads to be soldered to the board.

**13.DC Motor:**

Working principle - The principle of working of a DC motor is that "whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force". ... Above animation helps in understanding the working principle of a DC motor. When armature windings are connected to a DC supply, current sets up in the winding.

**14.Resistor Box:**

Working principle - Resistors are the most commonly used components in electronic circuits and devices. A Resistor works on the principle of Ohm's law and the law states that the voltage across the terminals of a resistor is directly proportional to the current flowing through it. The unit of resistance is Ohm.

 

# References
[1]Video by Mechse at Illinois,(May 4, 2017).Retreived from https://www.youtube.com/watch?v=pgtKwCLNf2Y.

[2]Book by Y.C Koo,Elmi A.B,Wan Amir Fuad Wajdi (2012),Retreived From 
https://www.sciencedirect.com/science/article/pii/S1877705812026100.

[3]Video by DrGueor2001 ,(Oct 22, 2012)..Retreived from https://www.youtube.com/watch?v=P5j619mdesM.

[4]Video by Creative Engineer, (Jan 29, 2017).Retreived from https://www.youtube.com/watch?v=t71fKz9pRvA.

[5]Video by Creepy Game (Mar 12,2016). Retreived from
https://www.youtube.com/watch?v=PF0xp5LmTiU

[6]Video by Suvarna Anand(Nov 26,2017). Retreived from
https://www.youtube.com/watch?v=2_zgnF4Ib2Y.


 
