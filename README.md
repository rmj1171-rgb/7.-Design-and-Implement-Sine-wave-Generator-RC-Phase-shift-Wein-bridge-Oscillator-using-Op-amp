# 7.-Design-and-Implement-Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillator-using-Op-amp
**Aim:**
To design and implement Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillato-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,3.3K,1.5K,33K,15K,1MΩ	2
7.	Capacitor	0.1 µF	3
8.	Connecting wires and probes	As required	


**THEORY:**

**RC PHASE SHIFT OSCILLATOR**

RC phase shift oscillator produces 360° of phase shift in two parts. Firstly,each and every RC pair in the feedback network produces 60° phase shift and totally there were three pairs, thus producing 180° Phase shift and secondly, the feedback input is given to the inverting terminal of op-amp to produce another 180° phase shift and a total phase shift of 360°.
The frequency of oscillation is given by fo = 1 /  6 (2RC ).If an inverting amplifier is used, the gain must be atleast equal to 29 to ensure the oscillations with constant .

**WIEN BRIDGE**

A bridge circuit with two components connected in series and parallel combination is used to archived the required of phase shift of 0o. When the bridge is balanced the phase shift of 0o is achieved and the feedback signal is connected to the positive terminal; of Op-amp. So the Op-amp is acting as a non-inverting amplifier and the feedback network do not provide any phase shift.
The frequency of oscillation is given by fo = 1/2πRC
 

**DESIGN:**

**RC PHASE SHIFT OSCILLATOR**

fo = 1 /  6 (2RC) Rf  29 R1
C = 0.01F, fo = 200 Hz.
R = 1 /  6 (2  f C ) = 3.3 k
Therefore, Choose R = 3.3k
To prevent loading,
R1  > 10 R
R1 =10 R = 33 k.
Rf = 29R1=1MΩ


**WIEN BRIDGE OSCILLATOR**

Select frequency f0 = 1KHz
fo = 1/2πRC
A = 1+(Rf / R1) = 3.
To find R & Rf.
Therefore Rf = 2R1 & assume C = 0.1μf & find R from
R=1/2πfC
=1/2*3.14*1*103*0.1*10-6
= 1.59KΩ.
Assume R1 = 10R & find Rf from Rf = 2R1
Therefore R1 = 1.5K *10=15KΩ
Rf = 15K *2=30KΩ


**PROCEDURE:**

1.	Connect the circuit as shown in fig. With the design values.
2.	Observe the output waveforms using a DSO.For obtaining sine wave adjust Rf.
3.	Measure the output wave frequency and amplitude.


  
  **RC PHASE SHIFT:**
  **CIRCUIT DIAGRAM**
  <img width="1280" height="656" alt="089617ca-c96f-4a3b-9f86-028c8108b639" src="https://github.com/user-attachments/assets/5388b581-aa3d-4e17-afac-b9884152dbda" />

  **MODEL GRAPH:**
  <img width="1280" height="682" alt="af5c9658-a9da-43e8-8ab4-1a777be5b571" src="https://github.com/user-attachments/assets/71be50df-511e-4ff3-b334-9f6b795f5246" />

  **TABULATION:**
  <img width="1280" height="523" alt="fa2d0e55-d20a-4d7a-bef1-c01ce0168a77" src="https://github.com/user-attachments/assets/732d50ef-4c71-4cf1-bff0-2283f2922bc5" />

  **GRAPH:**
  <img width="1059" height="484" alt="0410073c-34d2-4b30-80cf-bdecd821db6a" src="https://github.com/user-attachments/assets/105e68c0-832c-45ee-a14b-e89e7930082c" />

  **WEIN BRIDGE:**
  **CIRCUIT DIAGRAM**
  <img width="1280" height="1014" alt="27bb991f-2ff9-4052-bbf3-7720a925baa0" src="https://github.com/user-attachments/assets/5172dcd1-3d2b-4a45-9dd9-c32847000375" />

  **MODEL GRAPH:**
  <img width="1126" height="535" alt="55d7e919-168a-41fc-99b0-550e9943a098" src="https://github.com/user-attachments/assets/1f6c830b-ec31-4078-9593-f35cbc404c4f" />

  **TABULATION:**
  <img width="1280" height="598" alt="03fa3479-0f1e-4aaf-b20d-ffa7d5104432" src="https://github.com/user-attachments/assets/22267403-f083-4c57-aa35-13fc48cdae95" />
  **GRAPH:**
  <img width="1280" height="810" alt="e06f99f2-0eb3-4032-9159-5767bab2f744" src="https://github.com/user-attachments/assets/02a091ee-448f-4714-a66b-451541eeaf44" />

  **CALCULATION:**
  
  <img width="698" height="1280" alt="00abe548-d4ac-4445-8500-3870a3e078eb" src="https://github.com/user-attachments/assets/ddab223c-000f-40e8-bf67-d2b0e8c506c0" />

  



  **LTSPICE SIMULATION ND WAVE FORM:**
  
  **RC-SHIFT::**
  
  <img width="447" height="552" alt="28e61613-93bf-4660-9ab5-10ec71a69cf6" src="https://github.com/user-attachments/assets/a31ca938-7c4e-4c6d-ae8b-c37c8967f096" />
  <img width="567" height="746" alt="6b859482-7202-41da-a055-7852896ae92d" src="https://github.com/user-attachments/assets/b1125dce-0766-4487-abc5-f13d55940a18" />

  **WEIN-BRIDGE:**
  
  <img width="590" height="637" alt="9a769d17-71b2-4ff2-b0fd-284c481a00d3" src="https://github.com/user-attachments/assets/6c818422-2b31-4aa8-a31c-a6fe7ac7a505" />
  <img width="491" height="635" alt="b2aaec50-cdd6-48c4-a09b-de0cbd35c075" src="https://github.com/user-attachments/assets/ad40e615-5ba3-404f-8eeb-10ff7a5836df" />





**RESULT:**
Thus a RC Phase Shift and Wien Bridge oscillators designed and tested using op-amp IC 741.
 

