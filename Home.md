Welcome to the project-accela wiki!

This section is work-in-progress.
I plan on not only documenting my software, but also touch upon common standards found within BBS systems.
This includes the various specifications that make up the telnet protocol, as well as terminal specifications from ANSI and xterm.

## Formatting
Unless marked as _literal_, spaces are not to be taken literally, and are only there to improve readability.

### Argument formatting and escaping
* Character Escaping: `\arg`
* Optional argument: `[arg]`
* Required argument: `<arg>`
* Default value: `{arg}`
* Miscellaneous info: `(arg)`
* Multiple arguments can be supplied: `arg...`
* Literal `"arg"` or `arg`
* Acronym or predefined value `$arg`
  * For example `$ESC` refers to character 27, "escape".
  * See [[#predefined-values]].

### Predefined values
* `$ESC`: "Escape", character 27.
* `$CSI`: Control Sequence Inducer, AKA `$ESC\[`
* `$SP`: "Space", character 32.