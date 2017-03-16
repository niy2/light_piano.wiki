The project contains two models: Free Play Model and Study Model

## Free Play Model

This is the first model I built, and comes from the original idea. Five light sensors and a button is used to generate ten tones through a buzzer.

Once a light sensor is covered or touched, its resistance can change significantly. Using microcontroller(I used Arduino Uno) to detect this change. There are six analog pins in an Arduino Uno, five of them are used for five light sensors, a digital pin is connect with the button. When the button is unpressed, five sensors represent for "do, ri, mi, fa, so", if the button is pressed, then five sensors represent for "la, xi, do*, ri*, mi*" instead.

#### existing problem

There is no chord in this piano, which means, you can't play two tones at the same time. Because there is only one buzzer.

## Teaching Model

After built the last model, I was very excited about getting a new toy. However,