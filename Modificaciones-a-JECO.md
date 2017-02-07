## Algorithm (`jeco.core.algorithm`)
Ahora extiende de `AlgObservable`.  
Para hacer funcionar la GUI adecuadamente necesitábamos que el algoritmo nos avisara antes y después de terminar la ejecución, por lo que quitamos la extensión de la clase `Observable` e hicimos una propia que además de tener la función `notifyObservers` tuviera `notifyStart` y `notifyEnd`.  
Esta clase llamada `AlgObservable` se crea junto a su complementaria `AlgObserver` dentro del paquete `observer` en `jeco.core.util`.

Después modificamos la clase `GrammaticalEvolution` (`jeco.core.algorithm.moge`) para hacer uso de ello en la función `execute()`.
