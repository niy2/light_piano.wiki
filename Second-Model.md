
## How dose it work

I built this part in to a function, which can be called continuously from the main body. 

1. list the notes of the melody.
```ruby
int notes[]={3,5,9,8,5,4,3,3,3,4,5,6,5,3,5,9,8,5,4,3,5,5,6,7,8,8};
//tones of Edelweiss
```
2. create a variable "progress" to keep in the same page with main loop. While the program stays waiting uses' input, we need to make sure system still remember what was the last input 😂 . 
```ruby
int progress=0;
progress=startLearningEdelweiss(progress);

int startLearningEdelweiss(int progress)
{
   return progress;
}
```
call the function, trans progress between the func and main loop. 

3. let led lights up in order. If the sensor is pressed correctly, progress+1, next led lights up.
```ruby
int ledPin = (notes[progress]<6)?(notes[progress]+2):(notes[progress]-3);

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
```
Again, not the clearest way to write, you are very welcome to write you own codes. Just be careful with the numbers. Needs some patient to check if the number transition correctly from "progress" to "notes", to "ledPin", and to "key".
The progress decide which note needs to be played, the note played decide which led to light up, led decide which key(sensor) user should press, if user get it right, progress plus one.
To make it simpler, I make k0~k4 in to a int array.
```ruby
int key[]={k0,k1,k2,k3,k4};
```
4. don't forget make sounds during this process! Call the free play function at the same time.
```ruby
freePlay();
```