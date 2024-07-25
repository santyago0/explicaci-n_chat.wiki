# Ordenarporfusion
Para explicar el algoritmo de ordenamiento por fusión (merge sort) y realizar una prueba de escritorio con el vector dado, sigamos los pasos detalladamente.

### Algoritmo de Ordenamiento por Fusión

El algoritmo se divide en dos partes principales:

1. **Procedimiento `ordenarporfusión`**:
   - Divide el array en dos sub-arrays y los ordena recursivamente.
   - Fusiona los sub-arrays ordenados en uno solo.

2. **Procedimiento `fusionar`**:
   - Fusiona dos sub-arrays ordenados en un único array ordenado.

### Detalles del Algoritmo

#### Pseudocódigo:

```text
procedimiento ordenarporfusión(T[1..n])
  si n es suficientemente pequeño entonces insertar(T)
  sino
    matriz U[1..1 + ⌊n / 2⌋], V[1..1 + ⌊n / 2⌋]
    U[1..⌊n / 2⌋] ← T[1..⌊n / 2⌋]
    V[1..⌊n / 2⌋] ← T[⌊n / 2⌋ + 1..n]
    ordenarporfusión(U[1..⌊n / 2⌋])
    ordenarporfusión(V[1..⌊n / 2⌋])
    fusionar(U, V, T)

procedimiento fusionar(U[1..m+1], V[1..n+1], T[1..m+n])
  i, j ← 1
  U[m+1], V[n+1] ← ∞
  para k ← 1 hasta m + n hacer
    si U[i] < V[j]
      entonces T[k] ← U[i]; i ← i + 1
    sino T[k] ← V[j]; j ← j + 1
```

#### Prueba de Escritorio:

Para el vector: \([4, 2, 13, 9, 7, 3, 8, 6, 5, 1, 11]\)

1. **Primera llamada:**
   - `ordenarporfusión([4, 2, 13, 9, 7, 3, 8, 6, 5, 1, 11])`
   - Divide el vector en dos sub-vectores:
     - \(U = [4, 2, 13, 9, 7, 3]\)
     - \(V = [8, 6, 5, 1, 11]\)

2. **Ordenar `U`:**
   - `ordenarporfusión([4, 2, 13, 9, 7, 3])`
   - Divide \(U\) en dos:
     - \(U1 = [4, 2, 13]\)
     - \(U2 = [9, 7, 3]\)

3. **Ordenar `U1`:**
   - `ordenarporfusión([4, 2, 13])`
   - Divide \(U1\) en dos:
     - \(U1_1 = [4, 2]\)
     - \(U1_2 = [13]\)

4. **Ordenar `U1_1`:**
   - `ordenarporfusión([4, 2])`
   - Divide \(U1_1\) en dos:
     - \(U1_1_1 = [4]\)
     - \(U1_1_2 = [2]\)

5. **Fusionar `U1_1_1` y `U1_1_2`:**
   - `fusionar([4], [2], [4, 2])`
   - Resultado: \( [2, 4] \)

6. **Fusionar `U1_1` y `U1_2`:**
   - `fusionar([2, 4], [13], [4, 2, 13])`
   - Resultado: \( [2, 4, 13] \)

7. **Ordenar `U2`:**
   - `ordenarporfusión([9, 7, 3])`
   - Divide \(U2\) en dos:
     - \(U2_1 = [9]\)
     - \(U2_2 = [7, 3]\)

8. **Ordenar `U2_2`:**
   - `ordenarporfusión([7, 3])`
   - Divide \(U2_2\) en dos:
     - \(U2_2_1 = [7]\)
     - \(U2_2_2 = [3]\)

9. **Fusionar `U2_2_1` y `U2_2_2`:**
   - `fusionar([7], [3], [7, 3])`
   - Resultado: \( [3, 7] \)

10. **Fusionar `U2_1` y `U2_2`:**
    - `fusionar([9], [3, 7], [9, 7, 3])`
    - Resultado: \( [3, 7, 9] \)

11. **Fusionar `U1` y `U2`:**
    - `fusionar([2, 4, 13], [3, 7, 9], [4, 2, 13, 9, 7, 3])`
    - Resultado: \( [2, 3, 4, 7, 9, 13] \)

12. **Ordenar `V`:**
    - `ordenarporfusión([8, 6, 5, 1, 11])`
    - Divide \(V\) en dos:
      - \(V1 = [8, 6, 5]\)
      - \(V2 = [1, 11]\)

13. **Ordenar `V1`:**
    - `ordenarporfusión([8, 6, 5])`
    - Divide \(V1\) en dos:
      - \(V1_1 = [8]\)
      - \(V1_2 = [6, 5]\)

14. **Ordenar `V1_2`:**
    - `ordenarporfusión([6, 5])`
    - Divide \(V1_2\) en dos:
      - \(V1_2_1 = [6]\)
      - \(V1_2_2 = [5]\)

15. **Fusionar `V1_2_1` y `V1_2_2`:**
    - `fusionar([6], [5], [6, 5])`
    - Resultado: \( [5, 6] \)

16. **Fusionar `V1_1` y `V1_2`:**
    - `fusionar([8], [5, 6], [8, 6, 5])`
    - Resultado: \( [5, 6, 8] \)

17. **Ordenar `V2`:**
    - `ordenarporfusión([1, 11])`
    - Divide \(V2\) en dos:
      - \(V2_1 = [1]\)
      - \(V2_2 = [11]\)

18. **Fusionar `V2_1` y `V2_2`:**
    - `fusionar([1], [11], [1, 11])`
    - Resultado: \( [1, 11] \)

19. **Fusionar `V1` y `V2`:**
    - `fusionar([5, 6, 8], [1, 11], [8, 6, 5, 1, 11])`
    - Resultado: \( [1, 5, 6, 8, 11] \)

20. **Fusionar `U` y `V`:**
    - `fusionar([2, 3, 4, 7, 9, 13], [1, 5, 6, 8, 11], [4, 2, 13, 9, 7, 3, 8, 6, 5, 1, 11])`
    - Resultado final: \( [1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 13] \)

### Resultado Final

El vector ordenado después de aplicar el algoritmo de ordenamiento por fusión es:
\[ [1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 13] \]