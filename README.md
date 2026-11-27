# EXP-8-SIMULATION-OF-REGULATED-POWER-SUPPLY
Aim
To design and simulate a complete AC to DC power supply using LTspice, consisting of a transformer, bridge rectifier, smoothing capacitor, Zener diode, voltage regulator and load, and to observe the output waveform at each stage. 
Software Required
LTspice
Components Required
•	AC source 
•	Transformer 
•	Diodes – 4 
•	Smoothing capacitor 
•	Zener diode 
•	Series resistor 
•	Load resistor 
________________________________________
Procedure
1.	Double-click on the LTspice icon and open a new schematic window. 
2.	Pick and place the required components from the library and draw the transformer circuit using AC source, L1L_1, L2L_2 and coupling. 
3.	Run the simulation and observe the transformer secondary output. 
4.	Pick and place four diodes and draw the bridge rectifier circuit. 
5.	Run the simulation to obtain the rectified waveform. 
6.	Place the smoothing capacitor across the rectifier output. 
7.	Run the simulation again to observe the filtered DC waveform. 
8.	Add the Zener diode regulator with a series resistor and connect the load resistor. 
9.	Right-click each component and set the required values. 
10.	Save the file with a suitable name. 
11.	Click Run → Advanced → Transient Analysis and set the stop time, for example 60 ms. 
12.	Click Run and place the probe at each stage to observe: 
•	Transformer output 
•	Rectifier output 
•	Filter output 
•	Regulated output 
•	Load voltage <img width="558" height="283" alt="Screenshot 2026-11-27 105907" src="https://github.com/user-attachments/assets/201fcd5e-0824-4a98-8cbd-1cc7cf813c5f" />
<img width="567" height="277" alt="Screenshot 2026-11-27 105937" src="https://github.com/user-attachments/assets/fd380480-2cde-470b-a1cb-a43c34a9b3ef" />
<img width="550" height="281" alt="Screenshot 2026-11-27 105954" src="https://github.com/user-attachments/assets/73bfab7a-819f-46ba-8067-8325978e38f0" />
<img width="552" height="262" alt="Screenshot 2026-11-27 110012" src="https://github.com/user-attachments/assets/332b72d8-beed-406b-b13c-4b23e7117dbb" />
<img width="536" height="281" alt="Screenshot 2026-11-27 110026" src="https://github.com/user-attachments/assets/fec7d542-5762-4924-9589-77b72c81521f" />
<img width="546" height="271" alt="Screenshot 2026-11-27 110040" src="https://github.com/user-attachments/assets/38f7876d-c195-4a89-aa63-6d5ba514dd13" />






________________________________________
Observation




1. AC Input Waveform
The AC input waveform is observed in LTspice before applying it to the transformer.
2. Transformer Output
The transformer secondary output waveform is observed after running the simulation.
3. Signal Output – Without Filter
The output of the bridge rectifier is observed. The waveform is a pulsating DC waveform.
4. Signal Output – With Filter
The smoothing capacitor is connected across the rectifier output. The capacitor reduces the variations in the rectified waveform and produces a smoother DC output.
5. Stable Regulated DC Output
The Zener diode regulator and load are connected. A stable regulated DC output is obtained at the load.
________________________________________
Result


Thus, the regulated power supply was simulated using LTspice. The output waveform at each stage was observed and analysed, and a stable regulated DC output was obtained at the load. 
