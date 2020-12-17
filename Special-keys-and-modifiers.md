# Special keys and modifiers
In addition to reading which key was pressed during input, you can also read which
modifier keys which were held down during the keypress. There are two formats for this - VT and Xterm input sequences.

## VT format - `$CSI <key (%s)> [; <mod (%d)> ] ~` 
If the terminating character is '~', the first number must be present and is a keycode number,
the second number is an optional modifier value.

## Examples
* Example with no modifier: `$CSI 4~`
* Example with modifier `$CSI 4;2~`

### Value table
```
$CSI 1~    - Home     | $CSI 16~   -       | $CSI 31~   - F17
$CSI 2~    - Insert   | $CSI 17~   - F6    | $CSI 32~   - F18
$CSI 3~    - Delete   | $CSI 18~   - F7    | $CSI 33~   - F19
$CSI 4~    - End      | $CSI 19~   - F8    | $CSI 34~   - F20
$CSI 5~    - PgUp     | $CSI 20~   - F9    | $CSI 35~   -
$CSI 6~    - PgDn     | $CSI 21~   - F10   |
$CSI 7~    - Home     | $CSI 22~   -       |
$CSI 8~    - End      | $CSI 23~   - F11   |
$CSI 9~    -          | $CSI 24~   - F12   |
$CSI 10~   - F0       | $CSI 25~   - F13   |
$CSI 11~   - F1       | $CSI 26~   - F14   |
$CSI 12~   - F2       | $CSI 27~   -       |
$CSI 13~   - F3       | $CSI 28~   - F15   |
$CSI 14~   - F4       | $CSI 29~   - F16   |
$CSI 15~   - F5       | $CSI 30~   -       |
```

## Xterm format - `$CSI [mod (%d)] <key (%s)>` or `$CSI [1; <mod (%d)>] <key (%s)>`
If the terminating character is a letter, the letter is the keycode value,
and the optional number is the modifier value.

### Comment on unexpected/nonstandard behavior
During testing I've found that certain terminals (such as "Kitty") append `1;` to the modifier.
I have yet to find this mentioned anywhere in xterm documentation, and I'm uncertain as to why it does this.

For TUI, BBS or MUD developers, I recommend implementing support for this additional format to ensure compatibility across terminals.

### Examples
* Example with no modifier `$CSI F`
* Example with modifier `$CSI 5F`
* Example with modifier and nonstandard format `$CSI 1;5F`

### Value table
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

## Modifier values
The modifier is a digit that defaults to 1. After subtracting one (1) it becomes a bitmap of modifier keys being pressed:
`META-CTRL-ALT-SHIFT`, or in when represented as binary `8-4-2-1`.

### Examples
* `$CSI 4 ; 2 ~`
  * Key: End
  * Modifier(s): SHIFT
* `$CSI 6C`
  * Key: Arrow right
  * Modifier(s): SHIFT, CTRL

### Value table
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
### Example code (java)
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