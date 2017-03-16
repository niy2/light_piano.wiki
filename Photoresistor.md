![](https://acroname.com/sites/default/files/u9/reading_a_photoresisitor_using_reflex_1.jpg)

Photoresistor's resistance decreases with increasing incident light intensity. 

Its response speed usually around 10 milliseconds, fast enough for a piano. 

![](http://wx4.sinaimg.cn/mw690/0060qWorgy1fdoklfiw74j311k0s6tuo.jpg)

connect one side of the sensor with ground and the other between a 300Ω resistor and analog pin. The analog pin could read the voltage drop. If light intensity decrease, the value increase. Set a threshold value based on the environment.
````
const int th=1000; //this value needs to be revised to adjust actual circumstances. 
````

compare the analog pin reading value with the threshold.

```ruby
float l0=analogRead(A0);
float l1=analogRead(A1);
float l2=analogRead(A2);
float l3=analogRead(A3);
float l4=analogRead(A4);

k0 = (l0<th)?1:0;
k1 = (l1<th)?1:0;
k2 = (l2<th)?1:0;
k3 = (l3<th)?1:0;
k4 = (l4<th)?1:0;
```