# Dijkstra

![Imagen de WhatsApp 2024-07-24 a las 22 06 19_2709e8cf](https://github.com/user-attachments/assets/3f458033-4f55-45d6-ae2f-50100f4258fb)

El algoritmo en la imagen es el algoritmo de Dijkstra para encontrar el camino más corto en un grafo desde un nodo fuente hasta todos los demás nodos. Aquí te explico el algoritmo paso a paso y hago una prueba de escritorio con el grafo proporcionado:

### Algoritmo de Dijkstra

1. **Inicialización:**
   - `C` es el conjunto de nodos cuyo camino mínimo desde la fuente ya se ha determinado.
   - `D` es una matriz que guarda las distancias más cortas conocidas desde el nodo fuente hasta cada nodo.
   - Inicializamos `C` con el nodo fuente y `D` con las distancias desde el nodo fuente a todos los demás nodos.
   
2. **Bucle principal:**
   - Repetimos `n-2` veces (donde `n` es el número de nodos en el grafo).
   - En cada iteración, seleccionamos el nodo `v` que no está en `C` y que tiene la menor distancia conocida (`D[v]`).
   - Añadimos `v` a `C`.
   - Actualizamos las distancias mínimas conocidas a los nodos vecinos de `v`.

3. **Devolver el resultado:**
   - Al final, `D` contiene las distancias más cortas desde el nodo fuente a todos los demás nodos.

### Prueba de Escritorio

Supongamos que el nodo fuente es `A` y los nodos están etiquetados como `A=0`, `B=1`, `C=2`, `D=3`, `E=4`, `F=5`, `G=6`, `H=7`.

Inicialmente:
- `C = {A}`
- `D = [0, ∞, ∞, ∞, ∞, ∞, ∞, ∞]` (excepto `D[A] = 0`)

### Iteraciones

1. **Primera Iteración:**
   - Vecinos de `A`: `I, E, D, B`
   - Actualizamos `D`:
     - `D[I] = min(∞, 10) = 10`
     - `D[E] = min(∞, 30) = 30`
     - `D[D] = min(∞, 40) = 40`
     - `D[B] = min(∞, 45) = 45`
   - `C = {A, I}`
   - `D = [0, 45, ∞, 40, 30, ∞, ∞, ∞, 10]`

2. **Segunda Iteración:**
   - Nodo `I` tiene la menor distancia `10`.
   - Vecinos de `I`: `E`
   - Actualizamos `D`:
     - `D[E] = min(30, 15) = 15`
   - `C = {A, I, E}`
   - `D = [0, 45, ∞, 40, 15, ∞, ∞, ∞]`

3. **Tercera Iteración:**
   - Nodo `E` tiene la menor distancia `15`.
   - Vecinos de `E`: `F`
   - Actualizamos `D`:
     - `D[F] = min(∞, 20) = 20`
   - `C = {A, I, E, F}`
   - `D = [0, 45, ∞, 40, 15, 20, ∞, ∞]`

4. **Cuarta Iteración:**
   - Nodo `F` tiene la menor distancia `20`.
   - Vecinos de `F`: `G`
   - Actualizamos `D`:
     - `D[G] = min(∞, 35) = 35`
   - `C = {A, I, E, F, G}`
   - `D = [0, 45, ∞, 40, 15, 20, 35, ∞]`

5. **Quinta Iteración:**
   - Nodo `G` tiene la menor distancia `35`.
   - Vecinos de `G`: `C, H`
   - Actualizamos `D`:
     - `D[C] = min(∞, 55) = 55`
     - `D[H] = min(∞, 50) = 50`
   - `C = {A, I, E, F, G, C}`
   - `D = [0, 45, 55, 40, 15, 20, 35, 50]`

6. **Sexta Iteración:**
   - Nodo `H` tiene la menor distancia `50`.
   - `C = {A, I, E, F, G, C, H}`
   - `D = [0, 45, 55, 40, 15, 20, 35, 50]`

7. **Séptima Iteración:**
   - Nodo `D` tiene la menor distancia `40`.
   - `C = {A, I, E, F, G, C, H, D}`
   - `D = [0, 45, 55, 40, 15, 20, 35, 50]`

Finalmente, el conjunto `D` tiene las distancias más cortas desde `A` a todos los demás nodos:
- `D[A] = 0`
- `D[B] = 45`
- `D[C] = 55`
- `D[D] = 40`
- `D[E] = 15`
- `D[F] = 20`
- `D[G] = 35`
- `D[H] = 50`

Por lo tanto, los caminos mínimos desde `A` a todos los nodos están dados por estas distancias.

![image](https://github.com/user-attachments/assets/ae2651df-c587-42f0-90d1-ee7dfc4e6ef4)

