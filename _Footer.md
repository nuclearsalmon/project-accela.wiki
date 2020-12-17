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
  * See [predefined values](#predefined-values).

### Value allowance
* `%d`: Digits only.
* `%a`: Alphanumerics only.
* `%l`: Letters only.
* `%s`: String (any).
* `%(<custom condition>)`: Custom condition(s).

### Some common predefined values
More values can be defined in each wiki page, these are just some common ones. Additional values are usually at the bottom of said pages, or explained in a table with acronyms.
* `$ESC`: "Escape", character 27.
* `$CSI`: Control Sequence Inducer, AKA `$ESC\[`
* `$SP`: "Space", character 32.