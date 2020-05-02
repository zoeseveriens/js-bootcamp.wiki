
# Values  
Een moderne computer heeft zo'n 30 miljard _bits_ in zijn werkende geheugen. Om te kunnen werken met zoveel _bits_ zonder het overzicht kwijt te raken moeten we deze scheiden in chunks. Deze chunks noem je ook wel _values_ en representeren stukjes informatie. _Values_ kunnen stukjes tekst, nummers of functions etc. zijn.   


## Numbers
Values van het nummer type zijn nummers zoals `13`.  Fractional numbers worden geschreven met een `.` zoals `13.1`.   Voor hele grote of kleine getallen kun je scientific notation gebruiken door een `e` voor exponent toe te voegen. `2.998e8` = `299,800,000`

## Arithmetic
Arithmetic operators zoals `+`, `-` en `*`, `/` nemen twee getallen en maken daar een nieuw getal van. `*` en `/` gaan voor `+` en `-`. Als er geen haakjes in de som staan ga je gewoon van links naar rechts `1-2+1 = 0` `1-(2+1) = -2`

## Special numbers
Er zijn drie speciale values in JavaScript die als nummers gezien worden maar zich niet zo gedragen.  
`Infinity` Positief. Infinity - 1 is nog steeds infinity   
`-Infinity` Negatief    
`NaN` Not a number. Dit krijg je bij rekensommen die geen logisch resultaat opleveren bijv. `0/0 = Nan`

## Strings
Strings worden gebruikt om tekst weer te geven `'Dit is een string'` `"Dit is ook een string"`. Je kan _newlines_ alleen toevoegen zonder escaping wanneer je backticks gebruikt. Om dit in een string toe te voegen gebruik je een backslash.  
`\t` Tab  
`\n` Newline  
`\\` \ 
      
Je kan strings niet vermenigvuldigen, delen of aftrekken maar je kan de `+` operator wel gebruiken. Ze worden niet bij elkaar opgeteld maar wel aan elkaar vast gelijmd. `"Hal"` + `"lo"` wordt `"Hallo"` 

Getallen in `${}` in een string worden uitgerekend. `half of 100 is ${100/2}` wordt `"half of 100 is 50"` 
 
## Unary Operators
Niet alle operators zijn symbolen, sommigen worden geschreven als woorden zoals de `typeof` operator. `console.log(typeof 4.5)` geeft `number` als resultaat.  

## Boolean values
`True` en `false`  
`console.log(3 > 2)` geeft `true`  
`console.log(3 < 2)` geeft `false`

**Comparison**
* `<` kleiner dan
* `>` groter dan
* `<=` kleiner dan of gelijk aan
* `>=` groter dan of gelijk aan
* `==` gelijk aan
* `!=` niet gelijk aan

`NaN` kan nooit gelijk aan zichzelf zijn.

## Logical operators
Kunnen worden toegepast op boolean values.  
`&&` and. `console.log(true && false)` geeft `false` `console.log(true && true)` geeft `true`  
`||` or. `console.log(false || true)` geeft `true` `console.log(false || false)` geeft `false`  
`!` not. `!true` geeft false en `!false` geeft true  
