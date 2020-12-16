# Terminal
TBD.

## Input sequences

### Modifier keys


#### Example code (java)
```java
/*
 * @param modifier The modifier char (as int).
 * @return An array of modifier key states in the following order: { SHIFT, CTRL, ALT, META }.
 */
boolean[] calculateModKeys(int modifier){
    // Comes in an order of SHIFT, CTRL, ALT, META.
    boolean[] modifierBits = new boolean[]{ false, false, false, false };
    
    // Subtract 1 to create a valid bitmap
    modifier--;
    
    // Calculate which modifier keys were active
    for (int i = 0; i < 4; i++) {
        modifierBits[i] = ((modifier >> i) & 1) == 1;
    }
    
    return modifierBits;
}
```