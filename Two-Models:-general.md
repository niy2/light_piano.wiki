The project contains two models: Free Play Model and Study Model

## Free Play Model

This is the first model I built, and comes from the original idea. Five light sensors and a button is used to generate ten tones through a buzzer.

Once a light sensor is covered or touched, its resistance can change significantly. Using microcontroller(I used Arduino Uno) to detect this change. There are six analog pins in an Arduino Uno, five of them are used for five light sensors, a digital pin is connect with the button. When the button is unpressed, five sensors represent for "do, ri, mi, fa, so", if the button is pressed, then five sensors represent for "la, xi, do*, ri*, mi*" instead.



## Learning Model

After built the last model, I was very excited about getting a new toy. However, for people who can't play piano like me, won't able to play anything. Then I developed this "learning model". In this model, users can choose a melody to learn. After a melody is chosen, six leds will light up in certain sequence, indicating which light sensor is used for each tone. After user make a correct tone, next led will light up for next one.

For example, if user want to learn "Edelweiss". The first several tones are "3,5,2*,1*,5,4", For the starter, third led light up, suggesting users to press third sensor. After they've done that, third led turned off and fifth one turned on, and so forth.

#### existing problem

* There is no chord in this piano, which means, you can't play two tones at the same time. Because there is only one buzzer.
* In the learning model, due to the short checking circle of sensor's input, if a tone is identical with its adjacent one, the system can't make them different. For example, if a melody is "2,2,2,3". User press second sensor once, the system will consider it to be three times. 
