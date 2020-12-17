# Terminal - Input

## Character Sets

### CP437 / IBM437
As CP437 (also known as IBM437) is by far the most common charset for BBSes,
I figured it would be useful to have a section dedicated to it.

Regarding unprintable control characters, a hack that can be used to print them is to enable Doorway mode. Doorway mode has the effect of treating almost most characters literally, not inprepreting most of the C0 control characters.
Alternatively, if unicode is supported by the software, I recommend using that instead as doorway mode is poorly documented and has various caveats associated with it.

```
                            Code Page 437
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐
│   │_0 │_1 │_2 │_3 │_4 │_5 │_6 │_7 │_8 │_9 │_A │_B │_C │_D │_E │_F │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 0_│NUL│ ☺ │ ☻ │ ♥ │ ♦ │ ♣ │ ♠ │ • │ ◘ │ ○ │ ◙ │ ♂ │ ♀ │ ♫ │ ♫ │ ☼ │
│   │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │10 │11 │12 │13 │14 │15 │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 1_│ ► │ ◄ │ ↕ │ ‼ │ ¶ │ § │ ▬ │ ↨ │ ↑ │ ↓ │ → │ ← │ ∟ │ ↔ │ ▲ │ ▼ │
│   │16 │17 │18 │19 │20 │21 │22 │23 │24 │25 │26 │27 │28 │29 │30 │31 │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 2_│SP │ ! │ " │ # │ $ │ % │ & │ ' │ ( │ ) │ * │ + │ , │ - │ . │ / │
│   │32 │33 │34 │35 │36 │37 │38 │39 │40 │41 │42 │43 │44 │45 │46 │47 │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 3_│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ : │ ; │ < │ = │ > │ ? │
│   │48 │49 │50 │51 │52 │53 │54 │55 │56 │57 │58 │59 │60 │61 │62 │63 │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 4_│ @ │ A │ B │ C │ D │ E │ F │ G │ H │ I │ J │ K │ L │ M │ N │ O │
│   │64 │65 │66 │67 │68 │69 │70 │71 │72 │73 │74 │75 │76 │77 │78 │79 │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 5_│ P │ Q │ R │ S │ T │ U │ V │ W │ X │ Y │ Z │ [ │ \ │ ] │ ^ │ _ │
│   │80 │81 │82 │83 │84 │85 │86 │87 │88 │89 │90 │91 │92 │93 │94 │95 │
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 6_│ ` │ a │ b │ c │ d │ e │ f │ g │ h │ i │ j │ k │ l │ m │ n │ o │
│   │96 │97 │98 │99 │100│101│102│103│104│105│106│107│108│109│110│111│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 7_│ p │ q │ r │ s │ t │ u │ v │ w │ x │ y │ z │ { │ | │ } │ ~ │ ⌂ │
│   │112│113│114│115│116│117│118│119│120│121│122│123│124│125│126│127│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 8_│ Ç │ ü │ é │ â │ ä │ à │ å │ ç │ ê │ ë │ è │ ï │ î │ ì │ Ä │ Å │
│   │128│129│130│131│132│133│134│135│136│137│138│139│140│141│142│143│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ 9_│ É │ æ │ Æ │ ô │ ö │ ò │ û │ ù │ ÿ │ Ö │ Ü │ ¢ │ £ │ ¥ │ ₧ │ ƒ │
│   │144│145│146│147│148│149│150│151│152│153│154│155│156│157│158│159│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ A_│ á │ í │ ó │ ú │ ñ │ Ñ │ ª │ º │ ¿ │ ⌐ │ ¬ │ ½ │ ¼ │ ¡ │ « │ » │
│   │160│161│162│163│164│165│166│167│168│169│170│171│172│173│174│175│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ B_│ ░ │ ▒ │ ▓ │ │ │ ┤ │ ╡ │ ╢ │ ╖ │ ╕ │ ╣ │ ║ │ ╗ │ ╝ │ ╜ │ ╛ │ ┐ │
│   │176│177│178│179│180│181│182│183│184│185│186│187│188│189│190│191│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ C_│ └ │ ┴ │ ┬ │ ├ │ ─ │ ┼ │ ╞ │ ╟ │ ╚ │ ╔ │ ╩ │ ╦ │ ╠ │ ═ │ ╬ │ ╧ │
│   │192│193│194│195│196│197│198│199│200│201│202│203│204│205│206│207│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ D_│ ╨ │ ╤ │ ╥ │ ╙ │ ╘ │ ╒ │ ╓ │ ╫ │ ╪ │ ┘ │ ┌ │ █ │ ▄ │ ▌ │ ▐ │ ▀ │
│   │208│209│210│211│212│213│214│215│216│217│218│219│220│221│222│223│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ E_│ α │ ß │ Γ │ π │ Σ │ σ │ µ │ τ │ Φ │ Θ │ Ω │ δ │ ∞ │ φ │ ε │ ∩ │
│   │224│225│226│227│228│229│230│231│232│233│234│235│236│237│238│239│
├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
│ F_│ ≡ │ ± │ ≥ │ ≤ │ ⌠ │ ⌡ │ ÷ │ ≈ │ ° │ ∙ │ · │ √ │ ⁿ │ ² │ ■ │NBS│
│   │240│241│242│243│244│245│246│247│248│249│250│251│252│253│254│255│
└───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘

     Special control characters (some APIs will not print these)
┌───┬───┬───────────────────────────────────────────────────────────┐
│DEC│CHR│Description                                                │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 0 │NUL│ NUL (Null)                                                │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 1 │ ☺ │ SOH (Start of Header)                                     │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 2 │ ☻ │ STX (Start of Text)                                       │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 3 │ ♥ │ ETX (End of Text)                                         │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 4 │ ♦ │ EOT (End of Transmission)                                 │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 5 │ ♣ │ ENQ (Enquiry)                                             │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 6 │ ♠ │ ACK (Acknowledge)                                         │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 7 │ • │ BEL (Bell)                                                │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 8 │ ◘ │ BS (BackSpace)                                            │
├───┼───┼───────────────────────────────────────────────────────────┤
│ 9 │ ○ │ HT (Horizontal Tabulation)                                │
├───┼───┼───────────────────────────────────────────────────────────┤
│10 │ ◙ │ LF (Line Feed)                                            │
├───┼───┼───────────────────────────────────────────────────────────┤
│11 │ ♂ │ VT (Vertical Tabulation)                                  │
├───┼───┼───────────────────────────────────────────────────────────┤
│12 │ ♀ │ FF (Form Feed)                                            │
├───┼───┼───────────────────────────────────────────────────────────┤
│13 │ ♫ │ CR (Carriage Return)                                      │
├───┼───┼───────────────────────────────────────────────────────────┤
│14 │ ♫ │ SO (Shift Out)                                            │
├───┼───┼───────────────────────────────────────────────────────────┤
│15 │ ☼ │ SI (Shift In)                                             │
├───┼───┼───────────────────────────────────────────────────────────┤
│16 │ ► │ DLE (Data Link Escape)                                    │
├───┼───┼───────────────────────────────────────────────────────────┤
│17 │ ◄ │ DC1 (Device Control 1)                                    │
├───┼───┼───────────────────────────────────────────────────────────┤
│18 │ ↕ │ DC2 (Device Control 2)                                    │
├───┼───┼───────────────────────────────────────────────────────────┤
│19 │ ‼ │ DC3 (Device Control 3)                                    │
├───┼───┼───────────────────────────────────────────────────────────┤
│20 │ ¶ │ DC4 (Device Control 4)                                    │
├───┼───┼───────────────────────────────────────────────────────────┤
│21 │ § │ NAK (Negative Acknowledge)                                │
├───┼───┼───────────────────────────────────────────────────────────┤
│22 │ ▬ │ SYN (Synchronous Idle)                                    │
├───┼───┼───────────────────────────────────────────────────────────┤
│23 │ ↨ │ ETB (End of Transmission Block)                           │
├───┼───┼───────────────────────────────────────────────────────────┤
│24 │ ↑ │ CAN (Cancel)                                              │
├───┼───┼───────────────────────────────────────────────────────────┤
│25 │ ↓ │ EM (End of Medium)                                        │
├───┼───┼───────────────────────────────────────────────────────────┤
│26 │ → │ SUB (Substitute)                                          │
├───┼───┼───────────────────────────────────────────────────────────┤
│27 │ ← │ ESC (Escape)                                              │
├───┼───┼───────────────────────────────────────────────────────────┤
│28 │ ∟ │ FS (File Separator)                                       │
├───┼───┼───────────────────────────────────────────────────────────┤
│29 │ ↔ │ GS (Group Separator)                                      │
├───┼───┼───────────────────────────────────────────────────────────┤
│30 │ ▲ │ RS (Record Separator)                                     │
├───┼───┼───────────────────────────────────────────────────────────┤
│31 │ ▼ │ US (Unit Separator)                                       │
├───┼───┼───────────────────────────────────────────────────────────┤
│255│NBS│ NBSP (Non Breaking Space)                                 │
└───┴───┴───────────────────────────────────────────────────────────┘
```

---

## Mouse Tracking
Most linux terminals seem to have implemented support for mouse tracking, however most BBS-aimed terminals don't, or they deviate from the standards set by Xterm.

### Xterm format
Xterm supports a variety of mouse modes,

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
