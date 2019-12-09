## Sub-System Name:
*Hour Representation*

**Materials Required**

1.foam sheet

2.acrylic sheet

3.nylon rod

4.nuts

5.bolts

6.15 teathed gear of dia=3cm

7.glue

8.aurdino

9.stepper motor 

10. wires 

11.limit switches


first, a frame of length 13cm by 5cm of foam sheet is made and a depth of 0.6cm by 0.6cm is cut out now a thin foam sheet is fixed in it to make a Chanel and a rack cut from acrylic sheet of length 13cm by 4cm is placed in the Chanel and is now free to slide in it this is now fixed in the main clock frame using glue now two limit switches are fixed at the top and bottom of the foam frame so that after completion of 12 hrs the limit switch is pressed by the rack and the stepper motor rotates in opposite direction and the rack is moved up and at the top, there is another limit switch which changes the direction of rotation of stepper motor and reduces the speed and increases delay to 600.this system is then interconnected with seconds and minutes, after completion of one complete rotation of minutes hand the IR sensor detects black mark and rotates hour hand stepper motor with delay of 600 for 1 minute and the rack is moved down. 

## Interaction Aspect Details:
Aurdino controls the stepper motors  and the IR sensors

## Program:

void setup() {

  // put your setup code here, to run once:

pinMode(2,OUTPUT);

pinMode(3,OUTPUT);

pinMode(4,OUTPUT);

pinMode(5,OUTPUT);

pinMode(6,OUTPUT);

pinMode(7,OUTPUT);

pinMode(8,OUTPUT);

pinMode(9,OUTPUT);

pinMode(10,OUTPUT);

pinMode(11,OUTPUT);

pinMode(12,OUTPUT);

pinMode(13,OUTPUT);

pinMode(34,INPUT);

pinMode(35,INPUT);

Serial.begin(9600);

}



void loop() {

  // put your main code here, to run repeatedly:



  digitalWrite(10,HIGH);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

digitalWrite(13,LOW);

delay(30);



digitalWrite(10,LOW);

digitalWrite(11,HIGH);

digitalWrite(12,LOW);

digitalWrite(13,LOW);

delay(30);



digitalWrite(10,LOW);

digitalWrite(11,LOW);

digitalWrite(12,HIGH);

digitalWrite(13,LOW);

delay(30);



digitalWrite(10,LOW);

digitalWrite(11,LOW);

digitalWrite(12,LOW);

digitalWrite(13,HIGH);

delay(30);




if(digitalRead(34)==0)

  {

digitalWrite(6,HIGH);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(9,LOW);

delay(300);



digitalWrite(6,LOW);

digitalWrite(7,HIGH);

digitalWrite(8,LOW);

digitalWrite(9,LOW);

delay(300);


digitalWrite(6,LOW);

digitalWrite(7,LOW);

digitalWrite(8,HIGH);

digitalWrite(9,LOW);

delay(300);



digitalWrite(6,LOW);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(9,HIGH);

delay(300);

  }

 else

 { 

 digitalWrite(6,LOW);

digitalWrite(7,LOW);

digitalWrite(8,LOW);

digitalWrite(9,LOW);

delay(00);

}

if(digitalRead(35)==0)

  {

digitalWrite(2,HIGH);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(20);



digitalWrite(2,LOW);

digitalWrite(3,HIGH);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(20);



digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,HIGH);

digitalWrite(5,LOW);

delay(20);


digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,HIGH);

delay(20);

  }

 else

 { 

 digitalWrite(2,LOW);

digitalWrite(3,LOW);

digitalWrite(4,LOW);

digitalWrite(5,LOW);

delay(00);

}

}







