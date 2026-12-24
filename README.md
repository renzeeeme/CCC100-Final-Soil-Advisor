Soil Advisor

A Processing sketch that turns raw soil readings into a simple status and plain-language advice.

Course: CCC100 Final Project
Members: Mark Lorenze B. Bonggot (add other members here, if any)
Date: December 2026

The problem

Young and new farmers often get soil sensor numbers (moisture, pH, EC, nutrients)
but don't know what to do with them. Soil Advisor takes six readings, marks each one LOW, OK or HIGH, 
and lists simple advice for every reading that isn't OK.

<img width="524" height="433" alt="image" src="https://github.com/user-attachments/assets/2690413c-40a6-433e-afd0-e277891d86f6" />

How to run
Install Processing 4.
Download or clone this repository.
Make sure the sketch file is named Soil_Advisor.pde and sits inside a folder named Soil_Advisor
(Processing requires the folder and file names to match).
Open Soil_Advisor.pde in Processing and click Run.

Controls
Key and controls 
UP / DOWN	Choose a reading
LEFT / RIGHT	Lower / raise the chosen reading (like typing in a sensor value)
R	Reset to the sample "problem soil"
Any other key	Shows an "Unknown key" message (nothing breaks)



Example
The sample soil starts with these readings:

Reading	    Value	      Status
Moisture	  45 %	      OK
pH	        4.8	        LOW
EC	        0.50 dS/m	  OK
Nitrogen	  30 ppm	    LOW
Phosphorus	150 ppm	    OK
Potassium	  300 ppm	    HIGH

How it works
Arrays store each reading's name, unit, value, limits and advice. Position i in every array describes the same reading.
draw() repaints the screen every frame, using a for loop to draw the six rows.
getStatus() compares a value to its low and high limits and returns LOW, OK or HIGH (if / else if / else).
keyPressed() reads the keyboard and changes the selected row or value.
changeValue() moves a reading by one step and keeps it inside its min and max.


AI-use statement
Tool: Claude (Anthropic).


Limitations and future work
Readings are typed in with the arrow keys. No real sensor is connected.
The ranges are examples, not real agronomy data. 
A future version could use crop-specific ranges from a trusted source.



