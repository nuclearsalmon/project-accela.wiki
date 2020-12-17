# Terminal - Input sequences

## Mouse Tracking
Most linux terminals seem to have implemented support for mouse tracking, however most BBS-aimed terminals don't, or they deviate from the standards set by VT and Xterm.

### Xterm format


### Netrunner format
Netrunner (a terminal for BBSing) deviates from the standard mouse protocols proposed by the xterm specifications.

* Initiated by `$CSI ? 1000 h`.
* Somewhat based on the Xterm spec, but not 100% compatible
  * **Values are offset by 40 instead of 32.**
  * The sequences are formatted as `$CSI M 0 <x (%s)> <y (%s)>`, does not follow Xterm specifications.
  * Only supports mode `1000`, meaning there is no support for movement tracking.
  * Deviates from xterm standard by only sending the starting click, meaning there is no support for mouse drag.

### SyncTERM format
SyncTERM (a terminal for BBSing) deviates from the standard mouse protocols proposed by the xterm specifications.

I haven't managed to get SyncTERM's mouse tracking to work,
but supposedly the following is true about it (take this with a grain of salt)...

* Initiated by `$CSI = 255 h` `$CSI ? 1000 h`.
  * `$CSI = 255 h` enables doorway mode, which supposedly is needed for it to work.
* Somewhat based on the Xterm spec, but not 100% compatible
  * The sequences are formatted the same as Xterm
  * Only supports mode `1000`, meaning there is no support for movement tracking.
  * Deviates from xterm standard by only sending the starting click, meaning there is no support for mouse drag.

### Value table
```
Mouse mod bits
             1
            2|
           4||
          8|||
        16||||
       32|||||
      64||||||
    128|||||||
      ||||||||
      vvvvvvvv
      00000000
      --^--^-^
        |  | |
more mods  | |
   modifiers |
        button

Button options
0 = MB1 pressed
1 = MB2 pressed
2 = MB3 pressed
3 = released
```

---

## Special keys and modifiers
In addition to reading which key was pressed during input, you can also read which
modifier keys which were held down during the keypress. There are two formats for this - VT and Xterm input sequences.

### VT format - `$CSI <key (%s)> [; <mod (%d)> ] ~` 
If the terminating character is '~', the first number must be present and is a keycode number,
the second number is an optional modifier value.

#### Examples
* Example with no modifier: `$CSI 4~`
* Example with modifier `$CSI 4;2~`

#### Value table
```
<esc>[1~    - Home        <esc>[16~   -            <esc>[31~   - F17
<esc>[2~    - Insert      <esc>[17~   - F6         <esc>[32~   - F18
<esc>[3~    - Delete      <esc>[18~   - F7         <esc>[33~   - F19
<esc>[4~    - End         <esc>[19~   - F8         <esc>[34~   - F20
<esc>[5~    - PgUp        <esc>[20~   - F9         <esc>[35~   -
<esc>[6~    - PgDn        <esc>[21~   - F10
<esc>[7~    - Home        <esc>[22~   -
<esc>[8~    - End         <esc>[23~   - F11
<esc>[9~    -             <esc>[24~   - F12
<esc>[10~   - F0          <esc>[25~   - F13
<esc>[11~   - F1          <esc>[26~   - F14
<esc>[12~   - F2          <esc>[27~   -
<esc>[13~   - F3          <esc>[28~   - F15
<esc>[14~   - F4          <esc>[29~   - F16
<esc>[15~   - F5          <esc>[30~   -
```

### Xterm format - `$CSI [mod (%d)] <key (%s)>` or `$CSI [1; <mod (%d)>] <key (%s)>`
If the terminating character is a letter, the letter is the keycode value,
and the optional number is the modifier value.

#### Examples
* Example with no modifier `$CSI F`
* Example with modifier `$CSI 5F`

#### Value table
```
<esc>[A     - Up          <esc>[K     -            <esc>[U     -
<esc>[B     - Down        <esc>[L     -            <esc>[V     -
<esc>[C     - Right       <esc>[M     -            <esc>[W     -
<esc>[D     - Left        <esc>[N     -            <esc>[X     -
<esc>[E     -             <esc>[O     -            <esc>[Y     -
<esc>[F     - End         <esc>[1P    - F1         <esc>[Z     -
<esc>[G     - Keypad 5    <esc>[1Q    - F2
<esc>[H     - Home        <esc>[1R    - F3
<esc>[I     -             <esc>[1S    - F4
<esc>[J     -             <esc>[T     -
```

---

### The modifier value
The modifier is a digit that defaults to 1. After subtracting one (1) it becomes a bitmap of modifier keys being pressed:
`META-CTRL-ALT-SHIFT`, or in when represented as binary `8-4-2-1`.

#### Examples
* `$CSI 4 ; 2 ~`
  * Key: End
  * Modifier(s): SHIFT
* `$CSI 6C`
  * Key: Arrow right
  * Modifier(s): SHIFT, CTRL

#### Value table
This is merely meant to be used as a bug/sanity check, 
I recommend using something akin to this [example](#modkey-example-code) if you want to calculate the value.

  Code   | Modifiers
-------- | -------------------------
   2     | Shift
   3     | Alt
   4     | Shift + Alt
   5     | Control
   6     | Shift + Control
   7     | Alt + Control
   8     | Shift + Alt + Control
   9     | Meta
   10    | Meta + Shift
   11    | Meta + Alt
   12    | Meta + Alt + Shift
   13    | Meta + Ctrl
   14    | Meta + Ctrl + Shift
   15    | Meta + Ctrl + Alt
   16    | Meta + Ctrl + Alt + Shift

<a name="modkey-example-code"></a>
#### Example code (java)
```java
/*
 * @param modifier The modifier char (as int).
 * @return An array of modifier key states in the following order: { META, CTRL, ALT, SHIFT }.
 */
boolean[] calculateModKeys(int modifier){
    // Order: { META, CTRL, ALT, SHIFT }.
    boolean[] modifierBits = new boolean[]{ false, false, false, false };
    
    // Subtract 1 to create a valid bitmap
    modifier--;
    
    // Calculate which modifier keys were active
    for (int i = 3; i >= 0; i--) {
        modifierBits[i] = ((modifier >> i) & 1) == 1;
    }
    
    return modifierBits;
}
```

---
