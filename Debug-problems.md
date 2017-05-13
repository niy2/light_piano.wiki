Here is some bugs I met during the process. Some are fixed, some remains puzzled me. I will list out some interesting ones for you guys to refer. 

### Ways to define cause the analog pins to fail

This is a very interesting problem which I believe may related to deeper language structures issue. The code below was a part of #defines borrowed from others:
````
#define C4 262
#define CS4 277
#define D4 294
#define DS4 311
#define E4 330
#define F4 349
#define FS4 370
#define G4 392
#define GS4 415
#define A4 440
#define AS4 466
#define B4 494
````
This part of code works just fine for them. However, interestingly, this cause my analog pins failed. Normally, there should be 5 pins, each controlled by a sensor. After adding these defines, sensor1 takes over A0,A3,A4; and sensor 2 takes control of A1 and A2.
It takes me hours to realize it's the number in defines cause the failure. Not yet knowing why.
Sometimes even feels creepy when thinking about this bug.:fearful:

### Use state machine

This is not technically a bug, without it, whole project won't be done.
At first, I didn't use state machine, the print message will come up repeatedly. That's obviously not what I want.

### "Math problem"

````
int ledPin = (notes[progress]<6)?(notes[progress]+2):(notes[progress]-3);
      //Serial.println(ledPin);
      if (notes[progress]<6)
      {
        digitalWrite(ledPin,HIGH);
        if ((key[ledPin-3]==0)&&(button==0))
        {
          progress++;
          digitalWrite(ledPin,LOW);
        }
      }
      else 
      {
        digitalWrite(ledPin,HIGH);
        digitalWrite(8,HIGH);
        if ((key[ledPin-3]==0)&&(button==1))
        {
          progress++;
          digitalWrite(ledPin,LOW);
          digitalWrite(8,LOW);
        }
      }
````
the learning function, the relation between ledPin and progress is very confusing, I made millions of mistakes here.

### A short ending

At the end of learning model, the last notes sometimes become extremely short.
To fix that, I add a one-line code:
````
if (progress==26)
      delay(200);
````
Not a very decent way, but efficient in a short term.
For the long term, I will add beats to every notes, which can solve a bunch of problems at the same time.  

### Interrupt

````
EIMSK |= _BV(INT0); // enable INT 0
EICRA &= ~_BV(ISC01); // interrupt when detect pin state changes. 
EICRA |= _BV(ISC00);
````
code above detect pin state changes and interrupt the loop into the function below.
````
ISR(INT0_vect) {
num = whiteKey();
 noInterrup();
}

void whiteKey()
{
  whichScale=!whichScale;
  Serial.print(whichScale);
  Serial.println(F("What??? You think you are the WhiteKey King?"));
}
````
However, I can't return normally into the loop function by using this function. 