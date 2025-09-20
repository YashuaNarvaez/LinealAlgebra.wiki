# **Extra**

En esta sección se profundiza en la estructura y funcionamiento interno del programa, incluyendo la clase **Main** y la clase abstracta **Teoremas**. Aquí se muestra cómo se manejan:

- La entrada de datos por parte del usuario.
- La visualización y cálculo de matrices (determinante, transpuesta, adjunta).
- La selección y ejecución de los teoremas implementados.

---
## **Main**
Clase principal que gestiona la ejecución del programa. Se encarga de recibir la matriz del usuario, mostrarla y guiar al usuario a través del menú de selección de teoremas.

``` Java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String op = "0";
        System.out.println("Bienvenido al programa de Teoremas de Determinantes!");
        System.out.println("Por favor, ingresa el tamaño de la matriz cuadrada (n x n):");
        int n = sc.nextInt();
        System.out.println("Ahora, ingresa los elementos de la matriz fila por fila");
        int matriz[][] = new int[n][n];
        System.out.println("Porfavor ten en cuenta que las matrices inician en 0 y no en 1");
        System.out.println("[x][y], donde x es la fila y y es la columna. Por ejemplo, [0][0] es el primer elemento de la matriz.");
        System.out.println("Teniendo esto en cuenta ya podemos empezar ");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print("Elemento [" + (i) + "][" + (j) + "]: ");
                matriz[i][j] = sc.nextInt();
            }
        }
```

---

Permite al usuario elegir como quieres visualizar la Matriz ya sea como una determinante, transpuesta o adjunta.
``` Java
        System.out.println("Perfecto! ahora visualicemos tu matriz:");
        Tools.mostrarMatriz(matriz);
        System.out.println("Perfecto! ahora me gustaria mostratrarte: \nEl determinante de tu matriz\nLa matriz transpuesta\nLa matriz adjunta \n(Presiona Enter para continuar)");
        sc.nextLine();
        int det = Tools.determinante(matriz);
        System.out.println("El determinante de tu matriz es: " + det);
        System.out.println("(Presiona Enter para continuar)");
        sc.nextLine();
        int [][] At = Tools.transpuesta(matriz);
        System.out.println("La transpuesta de tu matriz es:");
        Tools.mostrarMatriz(At);
        System.out.println("(Presiona Enter para continuar)");
        sc.nextLine();
        System.out.println("La matriz adjunta es:");
        Teoremas t;
```

---

Permite al usuario elegir qué teorema desea aplicar sobre la matriz y ejecutar la comprobación correspondiente, mostrando los resultados paso a paso.
``` Java
        do {
            op = "0";
            System.out.println("Que teorema te gustaria aplicar? \n1. Teorema 3.1 \n2. Teorema 3.2 \n3. Teorema 3.3 \n4. Teorema 3.4 \n5. Teorema 3.5 \n6. Teorema \n0. Salir" );
            op = sc.nextLine();
            switch (op) {
                case "1":
                    t = new Teorema31(matriz);
                    t.aplicar();
                    System.out.println("(Presiona Enter para continuar)");
                    sc.nextLine();
                    break;
                case "2":
                    t = new Teorema32(matriz);
                    t.aplicar();
                    System.out.println("(Presiona Enter para continuar)");
                    sc.nextLine();
                    break;
                case "3":
                    t = new Teorema33(matriz);
                    t.aplicar();
                    System.out.println("(Presiona Enter para continuar)");
                    sc.nextLine();
                    break;
                case "4":
                    t = new Teorema34(matriz);
                    t.aplicar();
                    System.out.println("(Presiona Enter para continuar)");
                    sc.nextLine();
                    break;
                case "5":
                    t = new Teorema35(matriz);
                    t.aplicar();
                    System.out.println("(Presiona Enter para continuar)");
                    sc.nextLine();
                    break;
                case "6":
                    t = new Teorema37(matriz);
                    t.aplicar();
                    System.out.println("(Presiona Enter para continuar)");
                    sc.nextLine();
                    break;
                case "0":
                    System.out.println("Gracias por usar el programa, hasta luego!");
                    break;
                default:
                    System.out.println("Opcion no valida, por favor intenta de nuevo");
            }
        }while(op == "0");
    } 
}
```

---

## **Teoremas**
Clase abstracta que representa la base para implementar diferentes teoremas que operan sobre una matriz cuadrada de enteros. Las subclases deben proporcionar la implementación del método "**aplicar**", que define la lógica específica del teorema.
``` Java
public abstract class Teoremas {

    protected static int[][] matriz;

    public Teoremas(int[][] matriz) {
        this.matriz = matriz;
  
    public abstract void aplicar();
}
```

[Volver a Home](1_Home)
