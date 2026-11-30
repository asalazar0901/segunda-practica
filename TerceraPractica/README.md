# Tercera práctica: montículo mínimo

Aylin Salazar Delgado · SOFT-10 Estructuras de Datos · C3-2026

Implementación en Java de un montículo mínimo con `ArrayList<Integer>`.
Admite enteros negativos y duplicados. No requiere librerías externas.

## Ejecutar

Se necesita un JDK 8 o posterior. Desde la carpeta `TerceraPractica`:

```sh
javac -encoding UTF-8 -d out src/MinHeap.java src/Main.java
java -cp out Main
```

También se puede abrir la carpeta en IntelliJ IDEA, configurar el JDK y ejecutar
el método `main` de `src/Main.java`.

## Funciones

- `insertar(int valor)`: agrega al final y ajusta recursivamente hacia arriba.
- `eliminarMin()`: retorna y elimina la cima; mueve el último elemento a la raíz
  y ajusta recursivamente hacia abajo.
- `peek()`: consulta el mínimo sin eliminarlo.
- `heapify(int[] valores)`: reemplaza el contenido con una copia del arreglo y
  construye el montículo desde el último padre hacia la raíz.
- El menú permite usar todas las operaciones y visualizar el arreglo interno.

`peek()` y `eliminarMin()` lanzan `NoSuchElementException` cuando está vacío;
el menú detecta este caso y muestra un mensaje. Un arreglo vacío en `heapify`
vacía la estructura; un arreglo nulo se rechaza.

## Desarrollo de la solución

1. Se representó el árbol completo en un arreglo dinámico, con la cima en 0.
2. Para un índice i se usaron padre (i - 1) / 2 e hijos 2i + 1 y 2i + 2.
3. Se implementaron los intercambios y los ajustes recursivos `upHeapify` y
   `downHeapify`, deteniéndolos cuando se cumple el orden o se alcanza un extremo.
4. Se construyó `heapify` ajustando los padres desde abajo. Las hojas ya cumplen
   la propiedad y no necesitan un ajuste inicial.
5. Se agregó el menú con validación de enteros y manejo de estructuras vacías.
6. En `Dijkstra.txt` se explica el uso de una cola de prioridad en caminos mínimos.

Insertar y eliminar cuestan O(log n); consultar cuesta O(1); construir mediante
`heapify` cuesta O(n). El almacenamiento ocupa O(n). Los ajustes recursivos
utilizan hasta O(log n) de pila.

## Ejemplo para comprobarlo

Con la opción 4 ingresar cinco valores: `9, 4, 7, 1, 4`.
La cima debe ser `1`. Al eliminar repetidamente, el resultado debe ser
`1, 4, 4, 7, 9`. Luego, consultar o eliminar debe mostrar que está vacío.
Probar también negativos, un solo elemento y reemplazar con un arreglo vacío.
