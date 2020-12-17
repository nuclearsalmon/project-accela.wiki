# Formatting Guidelines
The standards outlined here shall be used in all wiki pages for this project.
They exist to improve readability and make it easier to understand the requirements for certain sequences, commands and arguments.

**NOTE:** Unless marked as _literal_, spaces are not to be taken literally, and are only there to improve readability.

## Argument formatting and escaping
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

## Value allowance
* `%d`: Single numeric only.
* `%a`: Single alphanumeric character only.
* `%l`: Single letter only.
* `%s`: String (any length unless specified otherwise in a custom condition).
* `%(<custom condition>)`: Custom condition(s).

### Additional information
* `...` can be suffixed to indicate that any length is possible
  * Example: `%d...`
* `(length <%d> - <%d>)` can be suffixed to specify a custom length
  * Example: `%a(length 1-5)`
* `(range <%d> - <%d>)` can be suffixed to specify a custom range
  * Example: `%a(range 9-1005)`

And so on...

## Some common predefined values
More values can be defined in each wiki page, these are just some common ones. Additional values are usually at the bottom of said pages, or explained in tables with acronyms. Uppercase letters are not required, but strongly recommended.
* `$ESC`: "Escape", character 27.
* `$CSI`: Control Sequence Inducer, AKA `$ESC\[`
* `$SP`: "Space", character 32.