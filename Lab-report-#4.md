# Lab 4 - Op Amp

# By: Kayla Danicki and Truc Nguyen
# Summary
The goal of this lab was to explore and learn how to use op amps to construct basic amplifier and signal conditioning circuits to discover the performance limitation of each of the devices. 
# Materials
* DC Voltage Source
* Breadboard 
* Wires 
* 8 pin Op Amp Chip 
* Resistors (Values are given)
* Potentiometer 
# Assembly Procedures
For the circuits below, create a +15 and a -15 voltage source. Do this by connecting the ground port of one port pair to the ground source. With the same port pair, connect the voltage port to one positive bus and the opposing ground port of the other port pair. Then with the other port pair connect the voltage port to the breadboard in the other positive bus.
 
* Unity Gain Inverting Op Amp Circuit 
1. Gather the value given resistors, the op amp chip, wires, source, and breadboard.
2. Set up the circuit below to create the unity gain inverting op amp circuit. Use a potentiometer as the resistor connected to VC. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab04/blob/master/Unity%20Gain.png)

3. For final assembly, see the photo of the Unity Gain Inverting Op Amp Circuit in Testing Procedures. 

* Moderate Gain Inverting Op Amp Circuit 
1. Gather the value given resistors, the op amp chip, wires, source, and breadboard.
2. Set up the circuit below to create the moderate gain inverting op amp circuit. Use a potentiometer as the resistor connected to VC.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab04/blob/master/moderate%20gain.png)

3. For final assembly, see the photo of the Moderate Gain Inverting Op Amp Circuit in Testing Procedures. 

* High Gain Inverting Op Amp Circuit 
1. Gather the value given resistors, the op amp chip, wires, source, and breadboard.
2. Set up the circuit below to create the high gain inverting op amp circuit. Use a potentiometer as the resistor connected to VC.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab04/blob/master/high%20gain.png)

3. For final assembly, see the photo of the High Gain Inverting Op Amp Circuit in Testing Procedures. 

# Test Equipment
* Digital Multimeter 
* Digital Multimeter Lead Wires
* Lead Wire Alligator Clamps

# Test Procedures
The goal of all of the tests below were to find the values of Vo and Vi when +15 Volts and -15 Volts were applied to the circuits. 
* Unity Gain Inverting Op Amp
1. Complete Assembly described above.
2. Conduct two tests, one with +15V as the source and one with -15V as the source. 
3. To measure Vo and Vi, insert a wire in series with the components measuring. 
4. Attach the ground digital multimeter lead to a wire inserted into the ground bus and the voltage lead to the component measuring. For an example, see the image below. 
5. Tighten and loosen the potentiometer knob until the saturation point is reached. 
6. Record the Vo and Vi for 8 points before, at, and after the saturation point. 
7. Repeat steps 3 to 6 for +15 V and -15 V source.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab04/blob/master/Test1.jpg)

* Moderate Gain Inverting Op Amp
1. Complete Assembly described above.
2. Conduct two tests, one with +15V as the source and one with -15V as the source. 
3. To measure Vo and Vi, insert a wire in series with the components measuring. 
4. Attach the ground digital multimeter lead to a wire inserted into the ground bus and the voltage lead to the component measuring. For an example, see the image below. 
5. Tighten and loosen the potentiometer knob until the saturation point is reached. 
6. Record the Vo and Vi for 8 points before, at, and after the saturation point. 
7. Repeat steps 3 to 6 for +15 V and -15 V source.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab04/blob/master/Test2.jpg)

* High Gain Inverting Op Amp
1. Complete Assembly described above.
2. Conduct two tests, one with +15V as the source and one with -15V as the source. 
3. To measure Vo and Vi, insert a wire in series with the components measuring. 
4. Attach the ground digital multimeter lead to a wire inserted into the ground bus and the voltage lead to the component measuring. For an example, see the image below. 
5. Tighten and loosen the potentiometer knob until the saturation point is reached. 
6. Record the Vo and Vi for 8 points before, at, and after the saturation point. 
7. Repeat steps 3 to 6 for +15 V and -15 V source.

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab04/blob/master/Test3.jpg)

# Test Results
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab04/master/lab%204%2C%20result%201.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab04/master/lab%204%2C%20result%201%2C1.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab04/master/lab%204%2C%20resullt%202.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab04/master/lab%204%2C%20result%202%2C2.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab04/master/lab%204%2C%20result%203.png)
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab04/master/lab%204%2C%20result%203%2C3.png)

Part 4:
When the frequency reaches 41.25khz. 
# Discussion
1. Each amplifier performs closely to its expected theoretical performance with regard to gain. The gain values are calculated based on saturation points only, so they are not consistent. There are some decimal errors after each recording, but the range is not large and still acceptable (see test results above).
Circuit 1: gain ~ 1.
Circuit 2: gain ~ 35
Circuit 3: gain ~ 290
2. The limits of op amp circuits refer to the saturation points of each circuit. The voltage set up from voltage source were +/- 15V. Regard to the negative voltage input, maximum output voltage is 14V. While regard to the positive voltage input, maximum output voltage is 12.8V.
3. Based on the graphs provided in Test results section, circuit 1 results line consistently and symmetrically along the theoretical linear line. However, circuit 2 and 3 perform vertical linear line instead of inclined linear line like of circuit 1. This is because while collecting data, we only measured output voltage at 12.0V or 14.0 range without expanding the range further. 
4. According to our observation, the integrating and differentiating circuits perform the mathematical operations as expected. The differentiate op-amp converts the sine waves from the output channel to triangular-liked shape, while the integrate op amp does the opposite as it turns the triangular-liked shape to sine waves.