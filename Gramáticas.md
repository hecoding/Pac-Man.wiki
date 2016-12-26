Los '<' y '>' de las reglas son opcionales, los ponemos para distinguirlas de las funciones de PacMan.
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

#### 2. Gud
```EBNF
if ::= if(condition){expr}
ifelse ::= if(condition){expr}else{expr}
<condition> ::= <booleanfunc> | !<booleanfunc> | <booleanfunc> <booleanoperator> <booleanfunc> | <numberfunc> <numberoperator> <number> | <condition> <booleanoperator> <condition>
<booleanoperator> ::= && | ||
<booleanfunc> ::= todas las funciones de la api que devuelven booleano
<numberoperator> ::= == | != | < | > | <= | >=
<numberfunc> :== todas las funciones de la api que devuelven número (int o double)
<number> ::= <digit> | <number><digit>
<digit> ::= 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
```