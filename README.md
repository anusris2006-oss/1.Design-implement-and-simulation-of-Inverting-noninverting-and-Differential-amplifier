# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1420" height="829" alt="image" src="https://github.com/user-attachments/assets/358fe65e-be7d-4a50-b3da-dda21b40fbac" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1480" height="1080" alt="image" src="https://github.com/user-attachments/assets/df5a286d-319c-44d5-80ed-bc0a15f13cd7" />

  **MODEL GRAPH:**
<img width="1600" height="1411" alt="image" src="https://github.com/user-attachments/assets/e34f9490-0e86-4bb3-8c25-f545d442bb78" />

  **TABULATION:**
 <img width="1600" height="456" alt="image" src="https://github.com/user-attachments/assets/b73bcbf2-700d-42d9-93cd-56f3399f9ded" />

**MODEL CALCULATION:**
<img width="1599" height="575" alt="image" src="https://github.com/user-attachments/assets/ffbac770-2b8f-4183-9d30-1b8aa051cef7" />

**Graph:**
<img width="1481" height="1600" alt="image" src="https://github.com/user-attachments/assets/04e25fff-1d72-4392-a181-31dad105dd2d" />

**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1363" height="1080" alt="image" src="https://github.com/user-attachments/assets/ab15571e-7c8a-4c57-9d98-fa2ff91083e9" />

  **MODEL GRAPH:**
<img width="1399" height="865" alt="image" src="https://github.com/user-attachments/assets/203c72ab-e0a2-4a46-8b5b-7dda70294028" />

  **TABULATION:**
<img width="1490" height="404" alt="image" src="https://github.com/user-attachments/assets/6ddfc734-dfb6-4bc1-b5f3-287dbb495085" />
<img width="1600" height="336" alt="image" src="https://github.com/user-attachments/assets/92704498-c6e1-462d-8a20-d45e636038e3" />

**Graph:**
<img width="1600" height="1554" alt="image" src="https://github.com/user-attachments/assets/bf6736dc-1b43-4435-b3ea-a738f99ba46e" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1383" height="1022" alt="image" src="https://github.com/user-attachments/assets/76bbbcc1-5e01-4e16-9831-c5e3f7d4b7a6" />

  **MODEL GRAPH:**
<img width="1600" height="1359" alt="image" src="https://github.com/user-attachments/assets/ee0b1902-39ca-40c3-9a8b-9eff16d3a6e4" />

  **TABULATION:**
<img width="1414" height="637" alt="image" src="https://github.com/user-attachments/assets/0435a59e-9171-4c32-bd9c-13f78e04fa2a" />
<img width="1450" height="583" alt="image" src="https://github.com/user-attachments/assets/98bc5963-7183-4c08-aff8-fce6a2aee297" />

**Graph:**

<img width="1311" height="1600" alt="image" src="https://github.com/user-attachments/assets/d029177a-8446-42d9-b10c-2db37b726653" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  
  **Inverting amplifier**
  
  <img width="701" height="411" alt="Screenshot 2026-10-16 212446" src="https://github.com/user-attachments/assets/d2fc2e57-c173-4363-8554-19943eb78f5f" />
  <img width="1898" height="375" alt="Screenshot 2026-10-16 210400" src="https://github.com/user-attachments/assets/70f08863-f585-4d25-9b1f-85f821c7e438" />


  **Non inverting amplifier**
  
  <img width="430" height="388" alt="Screenshot 2026-10-16 212401" src="https://github.com/user-attachments/assets/73ab716f-5831-477b-b9f8-cb51c962e372" />
  <img width="1900" height="359" alt="Screenshot 2026-10-16 212607" src="https://github.com/user-attachments/assets/6c50170c-373f-401a-b350-645cdda413b3" />

  **Differential amplifier**
  
<img width="571" height="255" alt="Screenshot 2026-10-17 092859" src="https://github.com/user-attachments/assets/fce3a9cd-e1b3-4b7c-838e-675662e3a296" />
<img width="1903" height="373" alt="Screenshot 2026-10-17 092831" src="https://github.com/user-attachments/assets/820538d5-22f3-4f6d-8af3-af82f3704aad" />

  
**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






