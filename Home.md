# Laboratory Report for Lab 1 of BAE305 Spring 2024
# Lab 1 – Knowing your Instruments
* By: Abbie Davidson and Natalie Willett

# Summary
The goal of this lab is to learn how to use instruments in our lab, as well as practices and methods that are the most accurate/reliable for our goals throughout the semester. We measured resistance and capacitance using a digital multimeter (DMM), voltage from all outputs of the D.C. Power Supply using the DMM, and frequency and amplitude using multiple functions on the oscilloscope, as well as the DMM. Finally, we created a repository in GitHub to store the lab reports. This report is stored in this repository as a wiki. We found that all of our resistors and capacitors were in tolerance, all outputs of the Power Supply agreed with each other, and that the DMM is the most reliable measurement tool for peak amplitude and frequency.

# Materials
4 different resistors (any value), 4 different capacitors (three ceramic and one electrolytic)

# Assembly Procedures
The first objective of our lab was to measure the resistance of four resistors to confirm if they were within their tolerance values. We were given four resistors of different values (10 &Omega;, 150 &Omega;, 1500 k&Omega;, and 3300 k&Omega;) and a digital multimeter (Fluke DMM). In a Google Docs table, we first recorded the color codes associated with each resistor, along with its nominal value, and its minimum and maximum resistance according to tolerance. Then, we measured the resistance of each resistor using the Fluke DMM and compared it to calculated minimum and maximum values. We repeated this process for a 10 &Omega; resistor, a 150 &Omega; resistor, a 1500 k&Omega; resistor, and a 3300 &Omega; resistor. In the testing procedures, we discuss measurement and calculation methodology.


<p align="center">
  <img src=https://github.com/natwillett/BAE305-SP25-Lab1/blob/main/Resistors.jpg width=50%>
</p>


<p align="center">
  <img src=https://github.com/natwillett/BAE305-SP25-Lab1/blob/main/IMG_6606.JPG width=50%>
</p>

The second objective of our lab was to measure the capacitance of four capacitors (three ceramic capacitors and one electrolytic capacitor) using the Fluke DMM. We then needed to confirm that the capacitors were within their expected tolerance. Our group first used the Fluke DMM to measure capacitance and recorded the expected value and measured value in a table in Google Docs. We discuss the way we measured capacitance and determined if the capacitor was within tolerance in the testing procedures. We found that reversing the polarity (reversing the probes of the Fluke DMM) did not affect the measurement of the electrolytic capacitor and that all capacitors were within tolerance.

<p align="center">
  <img src=https://github.com/natwillett/BAE305-SP25-Lab1/blob/main/IMG_6607.JPG width=50%>
</p>

Then, we explored and learned how to use a D.C. Power Supply. First, we practiced setting it to different voltages (1.5 V, 7 V, and 12 V) by changing the main output voltage to those values. We kept the main output current to a minimum value (0.25 mA) during this process. After setting the voltage, we measured the main output, the 3.3/5.0 V output, and 12 V output using the Fluke DMM. The picture below shows our initial mistake when measuring these voltages. We were connecting the nodes of the DMM directly to the output terminals of the D.C. Power Supply. Once we were informed of the risks associated with this action, we connected secondary alligator clips to the output terminals and touched them with the probes of the DMM to measure voltage. We found that the value we set was consistent with the measured main output voltage and that the labels on the ports (3.3/5.0 V and 12 V) matched their measured outputs.

<p align="center">
  <img src=https://github.com/natwillett/BAE305-SP25-Lab1/blob/main/IMG_6608.JPG width=50%>
</p>

After learning how to use the D.C. Power Supply, we needed to confirm the accuracy of different oscilloscope measuring methods. We first connected a 10 k&Omega; resistor to a Function Generator which was set to produce a sine wave with a frequency of 2kHz and maximum amplitude. We then used the oscilloscope to measure the amplitude and frequency in three different ways. We counted the squares on the screen of the oscilloscope, utilized the movable cursors on the oscilloscope, and used the measurement features. Finally, we compared the oscilloscope methods with the Fluke DMM. To find the amplitude using the DMM, we measured the voltage across the resistor. To measure frequency, we used the frequency setting on the DMM and recorded the value in Hz on our Google Doc.

<p align="center">
  <img src=https://github.com/natwillett/BAE305-SP25-Lab1/blob/main/IMG_6609.JPG width=50%>
</p>


# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. DC Power Supply

# Test Procedures

To measure resistance using the Fluke DMM, we turned the knob on the DMM to measure resistance and connected leads to the V&Omega;Hz port and COM port. Next, we connected the probes of the Fluke DMM to the leads of the resistor, which was connected to a power source via breadboard. Then we recorded the measured value in the table.

To determine if a resistor was within tolerance, we calculated minimum and maximum resistance values. To do this, we first used the color code to determine the nominal resistance and tolerance of the resistor. The first and second bands represent numerical values, the third band represents the multiplier, and the fourth band represents the tolerance (usually 5%). Then, we multiplied the nominal resistance by its tolerance. The maximum is this value added to the nominal resistance, while the minimum was this value subtracted from the nominal resistance.

To measure capacitance using the Fluke DMM, we first turned the knob of the DMM to measure capacitance. Then, we connected leads to the V&Omega;Hz port and COM port. Finally, we connected the DMM probes to the anode and cathode of the capacitor. To determine if the capacitors were within tolerance, we read the values that were written on the capacitors, then used their nominal value and tolerance to calculate minimum and maximum values. We multiplied the nominal capacitance by its tolerance. The maximum is this value added to the nominal capacitance, while the minimum was this value subtracted from the nominal capacitance.

To use the oscilloscope to find the amplitude (voltage) and frequency, you can use one of three methods. You can count squares on the monitor, use the cursors, or use the measurement features. To use the square counting method, you must first establish the scale. In this particular lab, each square on the horizontal axis represented 250 &mu;s and each square on the vertical axis represented 2 V. We then were able to count the vertical squares to find amplitude and counted horizontal squares between the same spot in the wave, one period away to find frequency. To find frequency and amplitude/voltage by utilizing the movable cursors on the oscilloscope, you must use the knobs on the oscilloscope to the position the cursor. We moved the vertical cursor to the top of the sine wave and recorded the value that it displayed to find the amplitude/voltage. Then, we moved two horizontal cursors to the same place, one period away in the wave and found the difference to get frequency. The last way to find amplitude and frequency is to use the measurement features. We hit the measurement button on the oscilloscope and told it to measure amplitude and frequency by adjusting the parameters on the right hand side of the screen.


# Test Results
The results obtained for step 1 of this lab are shown in the table below.

**Resistor Values Table**
||Color 1|Color 2|Color 3|Tolerance Color|Expected Resistance Value (&Omega;)|Maximum Value(&Omega;)|Minimum Value(&Omega;)|Measured Value (&Omega;)|
|----------|----------|----------|----------|----------|----------|----------|----------|----------|
|Resistor 1|Brown|Black|Black|Gold|10|10.5|9.5|10.2|
|Resistor 2|Brown|Green|Brown|Gold|150|157.5|142.5|147.6|
|Resistor 3|Brown|Green|Green|Gold|1500k|1575k|1425k|1492k|
|Resistor 4|Orange|Orange|Red|Gold|3300|3465|3135|3310|
 
The results obtained for step 2 of this lab are shown in the table below.

**Capacitor Values Table**
||Expected Value (&mu;F)|Expected Tolerance(%)|Measured Value (&mu;F)|
|----------|----------|----------|----------|
|Capacitor 1|1.00|20|1.17|
|Capacitor 2|0.001|10|0.0014|
|Capacitor 3|0.0003|5|0.00034|
|Capacitor 4|100|20|97.7| 

The results obtained for step 3 of this lab are shown in the table below.

**Voltage Value Table**
|Output Voltage|Measured Output Voltage|Measured 12 V Voltage|Measured 3.3/5 V Voltage|
|----------|----------|----------|----------|
|1.5|1.5|12.01|5.235|
|7.0|7.01|12.01|5.235|
|12.0|12.00|12.01|5.236|

The results for step 4 of this lab are shown in the table below.

**Amplitude and Frequency Values Table**
|Measurement Method|Amplitude (V)|Frequency (kHz)|
|----------|----------|----------|
|"Counting squares" on the oscilloscope screen|6|2000|
|Using the moveable cursors on the oscilloscope|6.16|1886.79|
|Using the measurement features of the oscilloscope|6.24|1972|
|Fluke DMM|4.152|1916|

# Discussion

For step 1 of this lab, We were able to measure all four of the resistors. We found out that all of the resistors were within tolerance, as shown in the 'Resistor Values' Table. When we connected the positive and common leads to measure the resistance of the cables, we found a resistance of 0.2 &Omega;. If we subtract that number from what we measured, all of our measured resistances would still fall within their tolerance.

Following this portion of the lab, we were able to measure all four capacitors. We found that the digital multimeter did agree with the expected values, and all measured values were close enough within reason to the expected values. For the electrolytic capacitor we also found that polarity does affect the measurement. Electrolytic capacitors have a little cloth-like piece surrounded by an electrolyte in the middle, meaning they have polarized components. You have to have the correct polarity for it to function correctly. You want most of the charge to be in the outer foil rather than the inner one. If you inverse the polarity, it might work temporarily, but it will degrade much faster over time. Inversing the polarity could also make the capacitance appear lower than expected.

For the third part of this lab, we were able to measure the voltages at all outputs at 1.5 V, 7.0 V, and 12.0 V. While there were small differences, all measurements tended to align with the voltage value set on the D.C. Power Supply.

For the fourth and last part of this lab, we were able to measure the amplitude and frequency of the function generator connected to the 10K&Omega;  four different ways. We found that all of the instruments agreed on the frequency, however there was a difference in the amplitude measurement from the Fluke Digital Multimeter. We learned this is because the multimeter measure RMS (root mean square), which means it takes 1/sqrt(2) times the peak amplitude to get the amplitude it shows. Therefore, we trust the multimeter more to find the peak amplitude over the methods with the oscillator.

One main decision we made that had an initial impact on the results was how we were measuring the capacitors. we had our capacitors lined up on the breadboard for convenience when measuring, without realizing that doing so impacts how the capacitor will measure. Breadboards have metal strips underneath to connect the rows and columns, so when we had them on the board together, we unknowingly placed them in parallel. This made our initial measurements unreliable. For example, our first measurement for capacitor 2 was measuring as 1.10 &mu;F, but when we measured it again when it was the only element attached to the breadboard, it measured to be 1.4 nF. Another example is with capacitor 3, which initially incorrectly measured at 99 &mu;F. It was later measured to actually be 0.34 nF. 

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
The aim of this lab was to learn how to use instruments in our lab, as well as practices and methods that are the most accurate/reliable for our goals throughout the semester. We measured the resistance using the DMM and found that all resistors fell within tolerance. We measured the capacitance using the DMM and found all capacitors fell within tolerance. We also found that inversing the polarity does impact the measurement of the electrolytic capacitor. We found that all measurements agreed with each other when the voltage was measured from all outputs. When measuring the amplitude and frequency from the function generator, we realized the most accurate way to measure both was with the DMM instead of the functions on the oscilloscope. This method gave the most accurate reading for both frequency and amplitude.
