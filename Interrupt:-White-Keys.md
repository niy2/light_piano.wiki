    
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