## Prototipos de Gramatica
#### 1. Reactiva
```EBNF
<EXPR>::= IF ELSIF ELSE 
<IF>::= COND BLOCK
<ELSIF>::= COND BLOCK ELSIF | ELSIF | COND BLOCK 
<ELSE>::= BLOCK | 0
<BLOCK>::= ¿ACCION B? | ACCION | EXPR
<COND>::= CONDICIONAL | CONDICIONAL && CONDICIONAL | CONDICIONAL || CONDICIONAL | !CONDICIONAL
```

#### 2. Con bucles
```EBNF
<BLOCK>::= ACCION B | ACCION | EXPR | WHILE
<EXPR>::= IF ELSIF ELSE
<IF>::= COND BLOCK
<ELSIF>::= COND BLOCK ELSIF | ELSIF | COND BLOCK 
<ELSE>::= BLOCK | 0
<COND>::= CONDICIONAL | CONDICIONAL && CONDICIONAL | CONDICIONAL || CONDICIONAL | !CONDICIONAL
<WHILE>::= COND BLOQUE
```

#### 3. La gramática de la que se forjan los sueños
Los `<` y `>` indican no terminales.  
Una `expression` es una función que devuelve un valor.  
Una `action` es una función que no devuelve un valor (void).  
Un `statement` es la unión, no necesariamente tiene que devolver un valor.  
**Checkear que no sea ambigua y que sea reactiva**
```ebnf
<grammar> ::= <statement>
            | <selection-statement>
            | <grammar>
<selection-statement> ::= if( <condition> ){ <statement> }
                        | if( <condition> ){ <statement> } else { <statement> }
<statement> ::= <expression>
              | <action>
<expression> ::= <number-func>
               | <boolean-func>
<action> ::= todas las funciones de la API que devuelven void
<condition> ::= <boolean-func>
              | !<boolean-func>
              | <boolean-func> <boolean-operator> <boolean-func>
              | <number-func> <number-operator> <number>
              | <condition> <boolean-operator> <condition>
<boolean-func> ::= todas las funciones de la API que devuelven booleano
<boolean-operator> ::= &&
                     | ||
<number-func> ::= todas las funciones de la API que devuelven número (int o double)
<number-operator> ::= ==
                    | !=
                    | <
                    | >
                    | <=
                    | >=
<number> ::= 0
           | <nonzero-digit><digit-sequence>
<digit-sequence> ::= ''
                   | <digit>
                   | <digit><digit-sequence>
<digit> ::= 0
          | <nonzero-digit>
<nonzero-digit> ::= 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```
Esta gramática deja que las condiciones sean de largas cuanto quiera, pero no así el cuerpo de los ifs (`statement`), en el que sólo se puede ejecutar una función a la vez (si hace falta lo cambiamos, es añadir a `<statement>` un `| <statement>`). (La gramática tampoco tiene bucles, sólo ifs).  
Estamos pensando en dejar una sola condición en los ifs y que no se puedan encadenar, pero que en el cuerpo se puedan anidar más ifs.
##### Referencias
https://cs.wmich.edu/~gupta/teaching/cs4850/sumII06/The%20syntax%20of%20C%20in%20Backus-Naur%20form.htm  
https://www.cs.uaf.edu/2013/spring/cs331/lectures/lec-2013_01_30-bnf.html  
http://scg.unibe.ch/archive/masters/DeZa09a.pdf  
https://gist.github.com/rns/85c6d18fb62065ae1617#file-ambiguous  
https://cran.r-project.org/web/packages/gramEvol/vignettes/ge-intro.pdf  
http://stackoverflow.com/questions/14013792/how-to-implement-backus-naur-form-in-python  
http://stackoverflow.com/questions/4728073/what-is-the-difference-between-an-expression-and-a-statement-in-python  
