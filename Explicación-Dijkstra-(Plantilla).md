# Dijkstra
### Prueba de Escritorio del Algoritmo de Dijkstra

Vamos a usar la tabla proporcionada para seguir el algoritmo de Dijkstra paso a paso con el grafo dado. El nodo fuente será \(A\). La matriz de costos se interpreta como:

| De\A\Hasta | A  | B  | C  | D  | E  | F  | G  | H  | I  |
|------------|----|----|----|----|----|----|----|----|----|
| A          | 0  | 45 | ∞  | 40 | 30 | ∞  | ∞  | ∞  | 10 |
| B          | ∞  | 0  | 50 | ∞  | ∞  | ∞  | ∞  | ∞  | ∞  |
| C          | ∞  | ∞  | 0  | ∞  | ∞  | ∞  | 20 | 5  | ∞  |
| D          | ∞  | ∞  | ∞  | 0  | ∞  | 5  | ∞  | ∞  | ∞  |
| E          | ∞  | ∞  | ∞  | ∞  | 0  | 5  | ∞  | ∞  | ∞  |
| F          | ∞  | ∞  | ∞  | ∞  | ∞  | 0  | 15 | ∞  | ∞  |
| G          | ∞  | ∞  | ∞  | ∞  | ∞  | ∞  | 0  | 15 | ∞  |
| H          | ∞  | ∞  | ∞  | ∞  | ∞  | ∞  | ∞  | 0  | ∞  |
| I          | ∞  | ∞  | ∞  | ∞  | 5  | ∞  | ∞  | ∞  | 0  |

### Tabla de Seguimiento

| Paso | C    | S          | v | D[A] | D[B] | D[C] | D[D] | D[E] | D[F] | D[G] | D[H] | D[I] |
|------|------|------------|---|------|------|------|------|------|------|------|------|------|
| Inicio | {A}  | {B,C,D,E,F,G,H,I} | - | 0    | ∞    | ∞    | ∞    | ∞    | ∞    | ∞    | ∞    | 10   |
| 1    | {A,I}  | {B,C,D,E,F,G,H}   | I | 0    | 45   | ∞    | 40   | 15   | ∞    | ∞    | ∞    | 10   |
| 2    | {A,I,E}  | {B,C,D,F,G,H}   | E | 0    | 45   | ∞    | 40   | 15   | 20   | ∞    | ∞    | 10   |
| 3    | {A,I,E,F} | {B,C,D,G,H}   | F | 0    | 45   | ∞    | 40   | 15   | 20   | 35   | ∞    | 10   |
| 4    | {A,I,E,F,G} | {B,C,D,H}   | G | 0    | 45   | 55   | 40   | 15   | 20   | 35   | 50   | 10   |
| 5    | {A,I,E,F,G,H} | {B,C,D}   | H | 0    | 45   | 55   | 40   | 15   | 20   | 35   | 50   | 10   |
| 6    | {A,I,E,F,G,H,D} | {B,C}   | D | 0    | 45   | 55   | 40   | 15   | 20   | 35   | 50   | 10   |
| 7    | {A,I,E,F,G,H,D,B} | {C}   | B | 0    | 45   | 55   | 40   | 15   | 20   | 35   | 50   | 10   |
| 8    | {A,I,E,F,G,H,D,B,C} | {}   | C | 0    | 45   | 55   | 40   | 15   | 20   | 35   | 50   | 10   |

### Explicación del Proceso

1. **Inicio:**
   - `C` (conjunto de nodos visitados) comienza con el nodo inicial `A`.
   - `S` (conjunto de nodos no visitados) contiene todos los nodos excepto `A`.
   - `D` (distancias) se inicializan con `∞` excepto para el nodo inicial `A` que es `0`.
   - Elegimos `I` porque tiene la menor distancia `10` de los nodos no visitados.

2. **Paso 1:**
   - Añadimos `I` a `C`.
   - Actualizamos las distancias para los vecinos de `I`: `D[E]` se actualiza a `15`.

3. **Paso 2:**
   - Añadimos `E` a `C`.
   - Actualizamos las distancias para los vecinos de `E`: `D[F]` se actualiza a `20`.

4. **Paso 3:**
   - Añadimos `F` a `C`.
   - Actualizamos las distancias para los vecinos de `F`: `D[G]` se actualiza a `35`.

5. **Paso 4:**
   - Añadimos `G` a `C`.
   - Actualizamos las distancias para los vecinos de `G`: `D[C]` se actualiza a `55` y `D[H]` se actualiza a `50`.

6. **Paso 5:**
   - Añadimos `H` a `C`.
   - No hay más vecinos de `H` para actualizar.

7. **Paso 6:**
   - Añadimos `D` a `C`.
   - No hay más vecinos de `D` para actualizar.

8. **Paso 7:**
   - Añadimos `B` a `C`.
   - No hay más vecinos de `B` para actualizar.

9. **Paso 8:**
   - Añadimos `C` a `C`.
   - No hay más vecinos de `C` para actualizar.

Finalmente, la tabla completa sigue el proceso de Dijkstra, mostrando cómo se construyen las distancias mínimas desde el nodo `A` a todos los demás nodos del grafo.