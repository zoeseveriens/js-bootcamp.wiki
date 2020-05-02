**Global execution context**  
Window, word gelezen wanneer de file word aangemaakt.
Bestaat uit 2 delen: creation fase en execution fase. Eerst doe JS de creation fase dan de
execution fase.

**Creation fase**  
Eerst word alles opgeslagen in het geheugen, daarna word alles assigned
(bijv var dit = ‘hoi’)

**Execution fase**  
Code word uitgevoerd.

**Function execution context**  
Wordt aangemaakt wanneer een functie word gecalled   
( getThis() ) en creëert argumenten

Function declaration:  
function getThis () {
console.log(‘hallo’)
}

Function call:  
getThis()

## Hoisting 
Zet alle declaraties bovenaan van een variabele en een functie.

## Scope
Welke values en expressions er zichtbaar zijn en waar naar gerefereerd kunnen
worden.

**Global scope:** Is in de browser het window.
**Local scope:** Elke keer als je een function declaration doet word er een nieuwe scope
aangemaakt. Elke function heeft dus een een eigen local scope.
Je kan van local scope naar een global scope maar niet andersom.

**Function scope:** een var wordt gelimiteerd aan de function scope
Block scope: de let wordt gelimiteerd aan de block scope

//Global scope  

Function greetings() {  
//function scope of local scope  
Var Henk = ‘henk’ //function scope of local scope  

If (true) { //block scope GEEN nieuwe local scope  
Let henk2 = ‘henk2’ //block scope  
}
console.log(henk); //henk  
console.log(henk2); // ERROR, henk2 not defined  
}

## Closure 
Toegang hebben tot outer functions. Inner functions hebben toegang tot outer
functions (tot en met de global scope)

//Global scope  

Var henk1 = ‘henk1’  

Function func1() {  
//local scope  
Var henk2 = ‘henk2’  

   function func2 () {  
   //local scope  
   Var henk3 = ‘henk3’  
  }  
}

function greetings(name) {  
//local scope  
     setTimeout(function() {  
     //local scope  
     console.log('Hello ' + name)  
     }, 5000)  
}

greetings(‘henk')
