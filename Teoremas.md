## Explicación de los Teoremas
En esta sección se presentan los principales teoremas de Álgebra Lineal implementados en Java, junto con ejemplos prácticos que permiten visualizar y comprobar cada propiedad sobre matrices cuadradas. Cada teorema incluye:

- Una breve explicación teórica.
- Ejemplos que validan su demostración.
- Comprobaciones paso a paso usando métodos de la clase **Tools**.

---

### 1. Teorema 3.1
Los determinantes de una matriz y de su transpuesta son iguales; es decir, det(AT) = det(A)
``` Java
import java.util.Scanner;
public class Teorema31 extends Teoremas {
    Scanner sc = new Scanner(System.in);
    public Teorema31(int[][] matriz) {
        super(matriz);
    }

    @Override
    public void aplicar() {
        System.out.println("Bienvenido al Teorema 3.1!");
        System.out.println("El Teorema 3.1 propone que el determinante de una matriz nxn es iugal a el determiante de su transpuesta  \n(enter para continuar)");
        sc.nextLine();
        System.out.println("Vamos a empezar por visualizar tu matriz:");
        Tools.mostrarMatriz(matriz);
        System.out.println("(enter para continuar)");
        sc.nextLine();
        System.out.println("Y ahora caculemos el determinante de tu matriz...");
        int det = Tools.determinante(matriz);
        System.out.println("Determinante: " + det);
        System.out.println("(enter para continuar)");
        sc.nextLine();
        System.out.println("Ahora visualisemos la transpuesta de tu matriz:");
        System.out.println("Transpuesta:");
        int[][] At = Tools.transpuesta(matriz);
        Tools.mostrarMatriz(At);
        System.out.println("(enter para continuar)");
        sc.nextLine();
        System.out.println("Y ahora caculemos el determinante de la transpuesta...");
        int detAt = Tools.determinante(At);
        System.out.println("Determinante de la transpuesta: " + detAt);
        System.out.println("(enter para continuar)");
        sc.nextLine();
        System.out.println("Como pudiste observar el determinante de tu matriz es: " + det + " y el determinante de su transpuesta es: " + detAt + " por lo tanto, el Teorema 3.1 se cumple!");
    }
}
```

---

### 2. Teorema 3.2
Si la matriz B se obtiene intercambiando dos filas o intercambiando dos columnas de A entonces det(B) = −det(A).
``` Java
import java.util.Scanner;

public class Teorema32 extends Teoremas {
    public int[][] interF(int[][] matriz, int f1, int f2) {
        for (int j = 0; j < n; j++) {
            int temp = matriz[f1][j];
            matriz[f1][j] = matriz[f2][j];
            matriz[f2][j] = temp;
        }
        return matriz;
    }
    public int[][] interCol(int[][] matriz, int c1, int c2) {
        for (int i = 0; i < n; i++) {
            int temp = matriz[i][c1];
            matriz[i][c1] = matriz[i][c2];
            matriz[i][c2] = temp;
        }
        return matriz;
    }
    Scanner sc = new Scanner(System.in);
    public Teorema32(int[][] matriz) {
        super(matriz);
    }
    int n = matriz.length;
    int fila1 = 0;
    int fila2 = 0;
    int col1 = 0;
    int col2 = 0;
    int det = Tools.determinante(matriz);
    @Override
    public void aplicar() {
        System.out.println("Bienvenido al Teorema 3.2!");
        System.out.println("El Teorema 3.2 propone que si se intercambian dos filas o dos columnas de una matriz nxn, el determinante de la nueva matriz obtenida es igual al determinante de la anterior matriz pero con el signo invertido \n(enter para continuar)");
        sc.nextLine();
        if (n < 2) {
            System.out.println("La matriz debe ser al menos de tamaño 2x2 para aplicar este teorema.");
        } else if (det == 0) {
            System.out.println("El determinante de la matriz es 0, por lo tanto no se puede aplicar el teorema.");
        } else {
            System.out.println("Vamos a empezar por visualizar tu matriz:");
            Tools.mostrarMatriz(matriz);
            System.out.println("(enter para continuar)");
            sc.nextLine();
            System.out.println("Y ahora caculemos el determinante de tu matriz...");
            System.out.println("Determinante: " + det);
            System.out.println("(enter para continuar)");
            sc.nextLine();
            System.out.println("Te gustaria cambiar dos filas(0) o dos columnas(1)?");
            String opcion = sc.nextLine();
            switch (opcion) {
                case "0":
                    do {
                        System.out.println("Que fila te gustaria intercambiar? (0 = primera fila)");
                        fila1 = sc.nextInt();
                    } while (fila1 < 0 || fila1 >= n);
                    do {
                        System.out.println("Por que fila te gustaria intercambiar? (0 = primera fila)");
                        fila2 = sc.nextInt();
                    } while (fila2 < 0 || fila2 >= n || fila2 == fila1);
                    interF(matriz, fila1, fila2);
                    break;
                case "1":
                    do {
                        System.out.println("Que columna te gustaria intercambiar? (0 = primera fila)");
                        col1 = sc.nextInt();
                    } while (col1 < 0 || col1 >= n);
                    do {
                        System.out.println("Por que columna te gustaria intercambiar? (0 = primera fila)");
                        col2 = sc.nextInt();
                    } while (col2 < 0 || col2 >= n || col2 == col1);
                    interCol(matriz, col1, col2);
                    break;
                default:
                    System.out.println("Opcion no valida, se seleccionaran filas por defecto");
                    break;
            }
            System.out.println("Matriz modificada:");
            Tools.mostrarMatriz(matriz);
            System.out.println("(enter para continuar)");
            sc.nextLine();
            System.out.println("Y ahora caculemos el determinante de la matriz modificada...");
            int detMod = Tools.determinante(matriz);
            System.out.println("Determinante de la matriz modificada: " + detMod);
            System.out.println("(enter para continuar)");
            sc.nextLine();
            System.out.println("Como pudiste observar el determinante de tu matriz es: " + det + " y el determinante de la matriz modificada es: " + detMod + " por lo tanto, el Teorema 3.2 se cumple!");
        }
    }
}
```

---

### 3. Teorema 3.3
Si dos filas (columnas) de A son iguales, entonces det(A) = 0.`
``` Java
public class Teorema33 extends Teoremas{

    public Teorema33(int[][] matriz) {
        super(matriz);
    }

    @Override
    public void aplicar() {
        System.out.println("Se ha generado correctamente la matriz:)");
        Tools.mostrarMatriz(matriz);

        System.out.println("Ahora verificaremos si tiene dos filas identicas");
        if (verificarFilas(matriz)) {
            System.out.println("Determinante = 0 (Teorema 3.3 si se cumple. La matriz tiene dos filas iguales)");
        } else {
            System.out.println("No tiene dos filas identicas... El teorema 3.3 no se cumple.");
            int det = Tools.determinante(matriz);
            System.out.println("Su determinante es = " + det);
        }
    }
    public static boolean verificarFilas(int[][] matriz) {
        int n = matriz.length;

        // Comparar cada fila i con cada fila j (donde j > i)
        // Nos permite hacer una interaccion directa al recorrerlo y asi determinar si hay alguna igual
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                boolean igual = true;

                // Compara cada uno
                for (int k = 0; k < n; k++) {
                    if (matriz[i][k] != matriz[j][k]) {
                        igual = false; // Si uno es distinto, ya no son iguales y tendra determinante != 0
                        break;
                    }
                }
                // Si después de recorrer todas las columnas siguen iguales, entramos al teorema
                if (igual) {
                    return true;
                    //Si es verdadero, en el main se mostrara que es igual a 0.
                }
            }
        }
        return false;
    }
}
```

---

### 4. Teorema 3.4
Si una fila (columna) de A consta sólo de ceros, entonces det(A) = 0. 
``` Java
public class Teorema34 extends Teoremas {   
    public Teorema34(int[][] matriz) {
        super(matriz);
    }
    
    @Override
    public void aplicar() {
        int n = matriz.length;

        //imprime matriz
        System.out.println("Matriz:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(matriz[i][j] + " ");
            }
            System.out.println(" ");
        }

        //Checar si la matriz tiene columna de ceros
        boolean tieneColumnaCeros = false;
        for (int j = 0; j < n; j++) {
            boolean columnaCeros = true;
            for (int i = 0; i < n; i++) {
                if(matriz[i][j]!= 0) {
                    columnaCeros = false;
                    break;
                }
            }
            if(columnaCeros) {
                tieneColumnaCeros = true;
                break;
            }
        }

        //Checar si la matriz tiene fila de ceros
        boolean tieneFilaCeros = false;
        for (int i = 0; i < n; i++) {
            boolean filaCeros = true;
            for (int j = 0; j < n; j++) {
                if (matriz[i][j] != 0) {
                    filaCeros = false;
                    break;
                }
            }
            if (filaCeros) {
                tieneFilaCeros = true;
                break;
            }
        }

        //calcula el determinante usando clase externa llamada Determinante
        int det = Tools.determinante(matriz);
        System.out.println("Determinante de la matriz: " + det);
            
        //Evalua el Teorema 3.4
        if ((tieneFilaCeros || tieneColumnaCeros) && det == 0) {
            System.out.println("Se cumple el Teorema 3.4: Determinante = 0 al presentarse una fila o columna de ceros");
        } else if ((tieneFilaCeros || tieneColumnaCeros) && det != 0) {
            System.out.println("El Teorema 3.4 no se cumple");
        } else {
            System.out.println("El determinante es distante de cero y no hay fila o columna de ceros");
        }
    }
}
```

---

### 5. Teorema 3.5
public class Teorema35 extends Teoremas {

    Scanner sc = new Scanner(System.in);
    private int fila;
    private int escalar;

    /**
     * Constructor para inicializar el teorema 3.5
     * @param matriz matriz cuadrada
     */

    public Teorema35(int[][] matriz) {
        super(matriz); // Llama al constructor de la clase padre
        solicitarFila();
        solicitarEscalar();
    }

    private void solicitarFila() {
        Scanner sc = new Scanner(System.in);
        int n = matriz.length;
        System.out.println("Bienvenido al Teorema 3.5!");
        System.out.println("El Teorema 3.5 establece que si se multiplica una fila o columna de una matriz cuadrada por un numero real , el determinante de la nueva matriz sera igual al determinante original multiplicaada por el mismo numero real.");
        while (true) {
            try {
                System.out.print("Ingrese la fila a multiplicar (1 a " + n + "): ");
                fila = sc.nextInt() - 1; // convertir a índice 0-based
                if (fila < 0 || fila >= n) {
                    System.out.println("Error: La fila debe estar entre 1 y " + n + ".");
                    continue;
                }
                break;
            } catch (InputMismatchException e) {
                System.out.println("Error: Debe ingresar un número entero.");
                sc.next(); // limpiar buffer
            }
        }
    }
    
    private void solicitarEscalar() {
        Scanner sc = new Scanner(System.in);
        while (true) {
            try {
                System.out.print("Ingrese el escalar para multiplicar la fila " + (fila + 1) + ": ");
                escalar = sc.nextInt();
                break;
            } catch (InputMismatchException e) {
                System.out.println("Error: Debe ingresar un número entero.");
                sc.next(); // limpiar buffer
            }
        }
    }

  
    @Override
    public void aplicar() {
        int n = matriz.length;

        // Copiar matriz
        int[][] copia = new int[n][n];
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                copia[i][j] = matriz[i][j];
            }
        }

        // Multiplicar la fila
        for (int j = 0; j < n; j++) {
            copia[fila][j] *= escalar;
        }

        // Mostrar resultados
        System.out.println("Matriz original:");
        Tools.mostrarMatriz(matriz);
        System.out.println("(Presiona Enter para continuar)");
        sc.nextLine();

        System.out.println("\nMatriz con la fila " + (fila + 1) + " multiplicada por " + escalar + ":");
        Tools.mostrarMatriz(copia);
        System.out.println("(Presiona Enter para continuar)");
        sc.nextLine();

        // Determinantes
        int detOriginal = Tools.determinante(matriz);
        int detNueva = Tools.determinante(copia);

        System.out.println("\nDeterminante original: " + detOriginal);
        System.out.println("Determinante nueva: " + detNueva);
        System.out.println("¿Se cumple el teorema 3.5? " + (detNueva == detOriginal * escalar));
    }
}
```

---
### 6. Teorema 3.7
Si una matriz A = [aij] es triangular superior (inferior) (vea el ejercicio T.5, sección1.2), entonces det(A) = a11a22 · · · amn; es decir, el determinante de una matriz triangular es el producto de los elementos de la diagonal principal.
``` Java
public class Teorema37 extends Teoremas {

    public Teorema37(int[][] matriz) {
        super(matriz);
    }

    @Override
    public void aplicar() {
        int n = matriz.length;

        // Imprimir matriz
        System.out.println("Matriz:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.printf("%6d", matriz[i][j]);
            }
            System.out.println();
        }

        // Comprobar si es triangular superior o inferior
        boolean triangularSuperior = true;
        boolean triangularInferior = true;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (i < j) { // entrada por encima de la diagonal
                    if (matriz[i][j] != 0) {
                        // Para ser triangular inferior, todo arriba de la diagonal debe ser 0
                        triangularInferior = false;
                    }
                } else if (i > j) { // entrada por debajo de la diagonal
                    if (matriz[i][j] != 0) {
                        // Para ser triangular superior, todo abajo de la diagonal debe ser 0
                        triangularSuperior = false;
                    }
                }
            }
        }

        // Calcular producto de la diagonal principal
        long productoDiagonal = 1;
        for (int i = 0; i < n; i++) {
            productoDiagonal *= matriz[i][i];
        }

        // Calcular determinante con Tools (devuelve int en tu Tools; lo convertimos a long para comparar)
        int detInt = Tools.determinante(matriz);
        long det = detInt;

        System.out.println();
        if (triangularSuperior) {
            System.out.println("La matriz es triangular superior.");
        } else if (triangularInferior) {
            System.out.println("La matriz es triangular inferior.");
        } else {
            System.out.println("La matriz NO es triangular (ni superior ni inferior).");
        }

        System.out.println("Producto de la diagonal principal: " + productoDiagonal);
        System.out.println("Determinante (calculado por Tools.determinante): " + det);

        // Verificación del teorema (solo tiene sentido comprobar igualdad si es triangular)
        if (triangularSuperior || triangularInferior) {
            if (productoDiagonal == det) {
                System.out.println("Se cumple el Teorema 3.7: el determinante es igual al producto de la diagonal principal.");
            } else {
                System.out.println("No coincide el producto diagonal con el determinante. Revisa el cálculo o la matriz.");
            }
        } else {
            System.out.println("Nota: El Teorema 3.7 se aplica a matrices triangulares. Aquí solo mostramos el producto diagonal y el determinante para comparación.");
        }
    }
}
```

---

[Volver a Home](1_Home)  |  [Continuar a Extra](7_Extra)