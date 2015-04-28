Lexer
=====

Rules
-----

```
letter := [a-zA-Z_]
digit := [0-9]
digit_or_split := digit | '\''
hexdigit := digit | [a-fA-F]
hexdigit_or_split := hexdigit | '\''
alpha := letter | digit
identifier := letter alpha*
number_with_base := '0' letter hexdigit_or_split+
number_decimal := digit digit_or_split*
                | digit digit_or_split* '.' digit_or_split*
number_exponential := number_decimal
                    | number_decimal 'e' [+-]? number_decimal
number := number_with_base | number_exponential
string := '\'' special text '\''
        | '\"' special text '\"'
        | '\`' wysiwyg text '\`'
```