# Gramática
hacer que gane
Conseguir que gane

# Pac-Man

## Huida v2

Implementar un método de huida separado para que no nos lo "copien" los fantasmas cuanto Pacman se come una powerpill

Primero, emplear un método equivalente a la versión 1 que calculé una dirección por la que huir al fantasma más cercano. Si esa dirección está bloqueada se realizará la siguiente comprobación:

1. Si solo hay una dirección no opuesta a la calculada, tomarla.
2. En otro caso, decidir por cual de las dos direcciones perpendiculares huir en función a las direcciones de huida de los fantasmas por orden de cercanía. Si todo falla, random.

## Enum

Pendiente