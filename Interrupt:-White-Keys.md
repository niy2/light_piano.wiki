    
    EIMSK |= _BV(INT0);      
    EICRA &= ~_BV(ISC01);                  
    EICRA |= _BV(ISC00);