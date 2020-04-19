**BILL OF MATERIALS**

|SR. NO|PART NAME|MATERIAL with which it is made up of|SPECIFICATIONS of the part|QUANTITY required|
|----|----------|-----------------------------|----------------|-------------------|
|1|Blade|Metal|   |1|
|2|DC motor|-|12V,    |2|
|3|IR sensor|- |    |2|
|4|Indicators |LED|     |3|
|5|Battery| - | 12V    | 1|
|6|Butter Paper|- |     |  2  |
|7|control panel|rubber|     | 1|
|8|micro controller|arduino mega|AT2560  |1|
|9|Housing|Acrylic sheet|Tough,High strength  ||

**CIRCUIT DIAGRAM**
![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(8).png)




**FLOW CHART**



![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(9).png)

**3D DIAGRAM SUBSYSTEM**


![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(20).png)



2.

![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(21).png)



3.

![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(22).png)


4.


![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(23).png)


5.

![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(13).png)


6.


![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(14).png)



7.


![image](https://github.com/H-Division-2019-2020-Even/Repo-16/blob/master/Screenshot%20(15).png)



**FUNCTIONS**

|SL NO. |                FUNCTIONS	 |             SPECIFICATIONS|
|-------|--------------------|----------------------------|
|1.|	Rotation of tape holder|	DC motor rotates the tape holder.|
|2.|	Movement of tape	|Tape should move forward.|
|3.|	Rotation of front roller|	DC motor2 rotates the front roller.|
|4.|	Sensing process begins	|IR sensor should sense the length (=10cm) of the tape.|
|5.|	Indication1|	The green light indication.|
|6.	|Cutting	|The cutter should cut the tape after Indication1.|
|7.|	Indicating process complete|	IR sensor should sense the cut tape.|
|8.|	Indication2	|The yellow light indication.|
|9.|	End of tape indication|	The IR sensor should sense and give indication when the tape is about to end.|
|10.|	Indication3|	Red light on(End of tape)|


**PROGRAM FOR THE PROJECT**

#include <Servo.h> // Include the Servo library
int servoPin = 3; // Declare the Servo pin
Servo Servo1; // Create a servo object
int IRSensor = 2;
void setup() {
pinMode(11,OUTPUT);//pin for dc motor
pinMode(12,OUTPUT);//pin for dc motor
pinMode(13,OUTPUT)://pin for led bulb
pinMode (IRSensor, INPUT)//pin for ir sensor
Servo1.attach(servoPin)
Serial.begin(9600);
}
void loop() {
if(Serial.available())
{
char Serial_data=Serial.read();//reads the input from the user
Serial.println(Serial_data);
int statusSensor = digitalRead (IRSensor);
if(Serial_data=='a')
{
if (statusSensor == 0)
{
digitalWrite(13, HIGH);//LED BULD GLOWS
delay(3000)
digitalWrite(13,LOW);
digitalWrite(11,HIGH);//dc motor rotates
digitalWrite(12,LOW);
delay(1000);
digitalWrite(11,LOW);
digitalWrite(12,LOW);
Servo1.write(0);// Make servo go to 0 degrees
delay(100);
Servo1.write(90); // Make servo go to 90 degrees
delay(100);
Servo1.write(0); // Make servo go to 0 degrees again
delay(100);
//cuts the tape and goes back to its position
}
else
{
digitalWrite(13,LOW);
}
}
else if(Serial_data=='b')
{
if (statusSensor == 0)
{
digitalWrite(13, HIGH);//LED BULD GLOWS
delay(3000)
digitalWrite(13,LOW);
digitalWrite(11,LOW);//dc motor rotates
digitalWrite(12,HIGH);
delay(3000);
digitalWrite(11,LOW);
digitalWrite(12,LOW);
Servo1.write(0);// Make servo go to 0 degrees
delay(100);
Servo1.write(90); // Make servo go to 90 degrees
delay(100);
Servo1.write(0); // Make servo go to 0 degrees again
delay(100);
//cuts the tape and goes back to its position
}
else
{
digitalWrite(13,LOW);
}
}
}
}


**MOTOR SIZING**

   No. of DC Motors=2

   No of Servo Motor=1

*1.Tape roller*

  Total mass acting=500gm=0.5kg

  Radius=2cm

  Torque=m*r*FOS=0.5*2*1.5=1.5kgcm

  Motor sizing=60rpm

*2.Roller*

  Total mass acting=500gm=0.5kg

  Radius=2cm

  Torque=m*r*FOS=0.5*2*1.5=1.5kgcm

  Motor sizing=60rpm

*3.Tape cutting system*

  Servo motor will be used.

  **BATTERY SIZING**

  No. of motors=3

  Current supply=0.3A

  The machine should work efficiently for 4 hours.

   Battery Sizing= no. of motors*current supply*no. of hours

   So , battery sizing= 3*0.3*4=3.6Ah

