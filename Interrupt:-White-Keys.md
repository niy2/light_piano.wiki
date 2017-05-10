Only two pins on UNO is useful for interruption: digital 2 & 3.
0 stands for pin 2, 1 stands for pin 3.
    
    const int interruptNumber = 0; 

detect change of pin 2. 

    EIMSK |= _BV(INT0);      
    EICRA &= ~_BV(ISC01);                  
    EICRA |= _BV(ISC00);

interruption function:

    ISR(INT0_vect) {
    whiteKey();
    } 

    void whiteKey()
    {
    whichScale=!whichScale;
    Serial.print(whichScale);
    Serial.println(F("What??? You think you are the WhiteKey King?"));
    return;
    }