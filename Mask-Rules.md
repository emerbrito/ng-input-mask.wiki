## Rules
The following are the predefined mask rules:

 Rule | Description 
:----:|:------------
 9 | Accepts any digit between 0 and 9.
 0 | Accepts any digit between 0 and 9 or space.
 \# | Same as rule 9. Also allows + (plus) and - (minus) signs.
 L | Accepts any letters (a-z and A-Z).
 ? | Accepts any letter (a-z and A-Z) or space.
 & | Accepts any character except a space. Equivalent to \S in regular expressions.
 C | Accepts any character. Equivalent to . in regular expressions.
 A | Alphanumeric. Accepts letters and digits only.
 a | Alphanumeric or space. Accepts letters, digits and space.

### Escaping Rules
Use the character `|` (pipe) to escape any of the mask rules and use them as literals.

#### Example
"A" is the _Alphanumeric_ rule.  
If your mask needs to start with the literal 'A' followed by numbers (e.g.: A9512) you can escape it using pipe (`|`):

````html
|A9999
````

### Custom Rules
See [Custom Rules](https://github.com/emerbrito/ng-input-mask/wiki/Custom-Rules) for more details.
