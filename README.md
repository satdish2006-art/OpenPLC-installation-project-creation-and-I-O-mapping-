# OpenPLC-installation-project-creation-and-I-O-mapping-
Aim 
To install and explore OpenPLC, create a basic IEC 61131-3 project and verify digital input/output mapping. 
Learning Objectives 
•	Understand OpenPLC Editor and Runtime roles. 
•	Create a first Ladder Logic program. 
•	Map one physical or simulated input to one output. 
•	Observe the PLC scan/control cycle and test the program. 
Required Components / Software 
•	PC/laptop 
•	OpenPLC Editor and Runtime 
•	Push button or digital input 
•	LED or digital output indicator 
•	Optional PLC trainer / simulator 
Theory 
OpenPLC is an open-source PLC environment intended for IEC 61131-3 programming. A typical workflow is: create the control logic in the Editor, compile it, deploy to a Runtime target, start execution and monitor variables. Modern OpenPLC Runtime v4 is a headless runtime controlled by the Editor. For teaching, a Windows/Linux PC can be used as the soft-PLC target, while physical I/O can be added later. 
 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
Input 	%IX0.0 / digital input 	Push button / simulator input 
Output 	%QX0.0 / digital output 	LED / simulator output 
Common 	0 V / GND 	Reference as required by the hardware 
 
Procedure 
1.	Install OpenPLC Editor and Runtime appropriate to the lab PC/target. 
2.	Create a new project and select Ladder Logic. 
3.	Create variables for one digital input and one digital output. 
4.	Assign the input and output locations according to the selected target. 
5.	Create a rung: START_INPUT -> OUTPUT. 
6.	Compile/build the project and download/run it on the Runtime target. 
7.	Toggle the input and verify that the output follows it. 
8.	Stop the PLC, change the rung to include a NOT/NC condition, rebuild and repeat. 
Program / Logic 
<img width="1395" height="187" alt="image" src="https://github.com/user-attachments/assets/96933af5-0065-4b3d-ab9c-34dd81545b23" />
<img width="1421" height="197" alt="image" src="https://github.com/user-attachments/assets/6d7844ab-6d10-4ff1-8d1b-45851bec8b29" />
Result 
The student successfully creates, maps and tests a basic OpenPLC program. 
