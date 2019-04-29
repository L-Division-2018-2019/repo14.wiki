# Sprint 1
## Building phase
### Name of the subsystem
* Checking the availability of the paper and movement of the paper.
### Fabrication Plan.
We made a hole of rectangular shape on the foam sheet to fix IR sensor ,so that IR sensor could detect the  paper.
A motor was fixed to the roller which cause movement of the paper.The roller was placed on the holders.
### Interaction aspect details.
* Data interaction: When the IR sensor detects the paper the motor runs and the roller rotates.
* Material interaction:The paper which was detected by the IR sensor move towards the slider with the help of the roller.
### Program


int led1 = 4;

int led2 = 5;

 
void setup() 

{

  Serial.begin(9600);

  pinMode(2,INPUT);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);

  pinMode(led1, OUTPUT); 

  pinMode(led2, OUTPUT); 


}


void loop()

{

  if(digitalRead(2)==0)

  {

      digitalWrite(led2, HIGH);   
      delay(1000);               
      digitalWrite(led2, LOW);   
      delay(1000);
      
      digitalWrite(12,LOW);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      delay(13000);
      
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
  

  }

  else

  {

      digitalWrite(led1, HIGH);   
      delay(1000);               
      digitalWrite(led1, LOW);   
      delay(1000); 
    
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);

  }

}


### Built in subsystem
![03f14262-673e-4d6f-8b8c-8fe1d06183f9](https://user-images.githubusercontent.com/46929415/56864255-ee681c00-69dd-11e9-952f-b80212fc4ae4.jpg)

## Testing phase
### Functionality test report
When IR sensor detects the paper the roller starts rotating which cause the movement of the paper.
The paper reaches the slider.



### Name of the subsystem
* Cutting of the paper.
### Fabrication Plan.
Two rods are taken of the length 25cm each.At their end c-shaped clamp is placed and  pulleys are placed and one of the pulley is attached with dc motor shaft.Then there is a clamp made by acrylic sheet and also blade is fixed to it and this clamp slides to an other end with the help of belt drive which is connected by the pulleys.

### Interaction aspects details.
* Data Interaction: When roller stops rotating the motor which is connected pulley of the belt drive starts rotating and the clamp to which blade is connected starts moving cutting of the paper takes place. 
* Material Interaction: The paper from the roller moves towards the slider.
### Program

int led1 = 4;

int led2 = 5;

 
void setup() 

{

  Serial.begin(9600);

  pinMode(2,INPUT);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

  pinMode(12,OUTPUT);

  pinMode(13,OUTPUT);

  pinMode(led1, OUTPUT);
 
  pinMode(led2, OUTPUT);
 

}


void loop()

{

  if(digitalRead(2)==0)

  {

      digitalWrite(led2, HIGH);   
      delay(1000);               
      digitalWrite(led2, LOW);   
      delay(1000);
      
      digitalWrite(12,LOW);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      delay(13000);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,LOW);
      digitalWrite(8,HIGH);
      delay(10000);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,LOW);
      delay(10000);
      digitalWrite(12,LOW);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      delay(4000);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,LOW);
      digitalWrite(8,HIGH);
      delay(10000);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,LOW);
      delay(10000);
      digitalWrite(12,LOW);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
      delay(4000);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,LOW);
      digitalWrite(8,HIGH);
      delay(10000);
       digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,LOW);
      delay(10000);
      digitalWrite(12,HIGH);
      digitalWrite(13,HIGH);
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);
  

  }

  else

  {

      digitalWrite(led1, HIGH);   
      delay(1000);               
      digitalWrite(led1, LOW);   
      delay(1000); 
    
      digitalWrite(7,HIGH);
      digitalWrite(8,HIGH);

  }

}


### Built in subsystem
![f669cc25-73ed-459f-af1d-76c2ec130a25](https://user-images.githubusercontent.com/46929415/56864469-2a03e580-69e0-11e9-8ad8-9f7eb9953ba4.jpg)


## Testing phase
### Functionality test report
When paper reaches the slider the blade attached to the clamp moves,with the movement of the clamp hence,the blade cuts the paper of particular length.



