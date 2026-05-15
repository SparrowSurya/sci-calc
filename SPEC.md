# Language Syntax

## Grammar
The grammar is written in [extended backus naur form](https://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_form).

```
assignment = name, "=", expr ;

expr    = bit_or ;

bit_or  = bit_xor, { "|", bit_xor } ;
bit_xor = bit_and, { "^", bit_and } ;
bit_and = add, { "&", add } ;

add     = mul, { ("+" | "-"), mul } ;
mul     = power, { ("*" | "/" | "%"), power } ;
power   = unary, [ "**", power ] ;

unary   = [ "+" | "-" | "~" ], atom ;

atom    = number
        | func
        | name
        | "(", expr, ")" ;

func    = name, "(", [ args ], ")" ;
args    = name, { ",", name } ;

number = decimal | scientific | binary | octal | hexadecimal ;

scientific = decimal, ( "e" | "E" ), [ "+" | "-" ], digit, { digit } ;

binary = "0", ( "b" | "B" ), binary_digit, { binary_digit } ;
octal = "0", ( "o" | "O" ), octal_digit, { octal_digit } ;
hexadecimal = "0", ( "x" | "X" ), hex_digit, { hex_digit } ;
decimal = digit, { digit }, [ ".", digit, { digit } ] ;

binary_digit = "0" | "1" ;
octal_digit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" ;
hex_digit = digit
          | "a" | "b" | "c" | "d" | "e" | "f"
          | "A" | "B" | "C" | "D" | "E" | "F" ;
digit   = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;

name    = alphabet, { alphabet } ;
alphabet = "a" | "b" | "c" | "d" | "e" | "f" | "g"
         | "h" | "i" | "j" | "k" | "l" | "m" | "n"
         | "o" | "p" | "q" | "r" | "s" | "t" | "u"
         | "v" | "w" | "x" | "y" | "z"
         | "A" | "B" | "C" | "D" | "E" | "F" | "G"
         | "H" | "I" | "J" | "K" | "L" | "M" | "N"
         | "O" | "P" | "Q" | "R" | "S" | "T" | "U"
         | "V" | "W" | "X" | "Y" | "Z" ;
```