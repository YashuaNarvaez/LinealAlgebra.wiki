# **Tools/Herramientas del programa**

La clase **Tools** contiene métodos matemáticos útiles para trabajar con matrices cuadradas en Java. Incluye funciones para calcular propiedades y operaciones sobre matrices.

---
## **1. Método determinante**
Calcula el determinante de una matriz cuadrada de forma recursiva, utilizando el método de cofactores (expansión por la primera fila).
``` Java 
public static int determinante(int[][] A) {
        int n = A.length;
        if (n == 1) {
            return A[0][0]; // Caso base con metodo Gaussiano visto en la guia: matriz 1x1
        }
        int det = 0;
        // Recorremos cada elemento de la primera fila
        for (int j = 0; j < n; j++) {
            // Construcción de la submatriz
            int[][] sub = new int[n-1][n-1];
            for (int i = 1; i < n; i++) {
                int colSub = 0;
                for (int k = 0; k < n; k++) {
                    if (k == j) continue; // Saltamos la columna j
                    sub[i-1][colSub++] = A[i][k];
                }
            }
            // Calculamos el signo (+ o -) según la posición
            int signo = (j % 2 == 0) ? 1 : -1;
            // Acumulamos el resultado usando recursividad
            det += A[0][j] * signo * determinante(sub);
        }
        return det;
    }
```

---

## **2. Metodo transversal**
Imprime la diagonal transversal (o secundaria) de una matriz cuadrada. La diagonal transversal va desde la esquina superior derecha hasta la esquina inferior izquierda.
``` Java
public static void Transversal(int[][] matriz) {
        int n = matriz.length;
        System.out.print("Transversal: ");
        for (int i = 0; i < n; i++) {
            System.out.print(matriz[i][n - 1 - i] + " ");
        }
    }
```

---

## **3. Metodo mostrarMatriz**
Muestra una matriz en formato de tabla.
``` Java
public static void mostrarMatriz(int[][] matriz) {
        int n = matriz.length;
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(matriz[i][j] + " ");
            }
            System.out.println();
        }
    }
```

---

## **4. Metodo transpuesta**
Calcula la transpuesta de una matriz cuadrada. La transpuesta se obtiene intercambiando filas por columnas.
``` Java
public static int[][] transpuesta(int[][] A) {
        int n = A.length;
        int[][] At = new int[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                At[j][i] = A[i][j];
            }
        }
        return At;
    }
```

---
## **5. Metodo adjunta**
Calcula la matriz adjunta (transpuesta de la matriz cofactores)
``` Java
 // calcula matriz adjunta (transpuesta de la matriz de cofactores)
    public static int[][] adjunta(int[][] matriz) {
        //aqui se usa metodo transpuesta de Tools
        return Tools.transpuesta(cofactores(matriz));
    }
```

---

[Volver a Home](1_Home)  |  [Continuar a Teoremas](6_Teoremas)