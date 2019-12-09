# Sub System: Carving Unit

## Fabrication Plan:

* 10 mm Foam Sheet
* Aluminium C Angle
* Nuts and Bolts
* 3 Racks
* 3 Pinions
* 2 MG995 Servo Motors
* 1 DC Motor

## Program:

int i=1;
void setup()
{
 pinMode(8,OUTPUT);
 pinMode(9,OUTPUT);
 pinMode(7,OUTPUT);
 pinMode(6,OUTPUT); 

}

void loop()
{
  if(i==1)
  {
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
  digitalWrite(7,LOW);
  digitalWrite(6,LOW);
  delay(3500);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(7,LOW);
  digitalWrite(6,LOW);
  delay(3000);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(7,HIGH);
  digitalWrite(6,LOW);
  delay(2500);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(7,LOW);
  digitalWrite(6,LOW);
  delay(3000);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
  digitalWrite(7,LOW);
  digitalWrite(6,LOW);
  delay(7000);
  digitalWrite(8,LOW);
  digitalWrite(9,LOW);
  digitalWrite(7,LOW);
  digitalWrite(6,LOW);  
  i++;
  }

}