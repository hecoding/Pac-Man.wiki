#1. Ejemplos fase 1

##1. Ejemplos de fenotipos

| Fenotipo         |    Puntos |                     Commit |
|:---------------- |----------:|---------------------------:|
| C?P?PCH          |      6580 |   [94a94e0](goo.gl/R7QXYq) |
| ?B?PC?BHCHC      |      9000 |   [94a94e0](goo.gl/R7QXYq) |

##2. Bugs descubiertos por la IA

| Nombre           | Fenotipo         |    Puntos |                     Commit |
|:---------------- |:---------------- |----------:|---------------------------:|
| RevEx            | E?PH             |      3000 |   [7b897cf](goo.gl/ukIObH) |


![RevEx](https://j.gifs.com/DRAPQY.gif)

***

#2. Ejemplos fase 2

##1. Serial Killer:

![Serial Killer](https://j.gifs.com/NxRpLL.gif)

El algoritmo aprovecha el multiplicador por comerse fantasmas, alcanzando puntuaciones altas (11000 puntos) muy rápidamente. Para ello, espera en una intersección a que se le acerquen los fantasmas.

```
if( getDistanceToClosestNonEdibleGhost >= 4 ){
    getDirectionTowardsClosestEdibleGhost
}
else{
    getDirectionAwayFromClosestNonEdibleGhost
}
```
![Serial Killer Fitness](http://i.imgur.com/BBwQWf5.png)

## 2. AggressiveRekt
Con controlador `AggressiveGhosts`
```
if( getDistanceToClosestNonEdibleGhost <= 20 ){ 
	getDirectionTowardsClosestPowerPill
 }
 else{ 
	getDirectionTowardsClosestPill
 }
```
![AggressiveRekt](http://i.imgur.com/ZXLmoIL.png)

## 3. Vado (BNF Alto nivel)
Fitness: 11900
Average Points: 88100.0
```
if( getDistanceToClosestEdibleGhost != getDistanceToClosestEdibleGhost ){ 
	if( getDistanceToClosestNonEdibleGhost < 20 ){ 
		huir
	 }
	 else{ 
		farmear
	 }
 }
 else{ 
	farmear
 }