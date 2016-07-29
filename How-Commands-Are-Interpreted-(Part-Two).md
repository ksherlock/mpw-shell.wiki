_This is how commands are interpreted in mpw-shell._

1. Join lines and remove `#` comments
2. parse control structures - `begin`/`end`, `(` ... `)`, `for`/`end`, `loop`/`end`, `;`, `|`, `||`, `&&`;
3. replace variables (and someday subshells)
4. split into tokens, remove quotes and escape characters
5. process file redirection
6. execute the command (builtin or external)