## Introducción
Esta WIKI documenta todo lo que he aprendido durante mi experiencia inicial con la programación en C# utilizando la plataforma .NET.

## Contenido

1. [Introducción](#introducción)
2. [Aprendizaje](#aprendizaje)
3. [Conclusiones](#conclusiones)

## Aprendizaje

### Uso básico de C#

#### Namespace y Clases
```csharp
using System;
```

```csharp
namespace PrimeraAplicacion
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Bienvenidos A mi primera clase");
        }
    }
}
```

Manejo de `Console.WriteLine()`
-------------------------------

Utilización de `Console.WriteLine()` para imprimir mensajes en la consola.

Atajo: `cw` para generar automáticamente `Console.WriteLine()`.

Constantes
----------

Declaración y uso de constantes mediante `const`.

```csharp
const int valor = 5;
```

Entrada y Salida de Datos
-------------------------

### Entrada de Datos

Utilización de `Console.ReadLine()` para recibir entrada del usuario.

### Formateo de Salida

Uso de interpolación de cadenas para formatear la salida.


```csharp
double area = 25;
Console.WriteLine($"El área del círculo es: {area}");
```

Operaciones Matemáticas
-----------------------

Uso de `Math`

Utilización de la clase `Math` para operaciones matemáticas.

Ejemplo: `Math.Pow()` para calcular potencias.

## Definición de un nuevo método

Cuando defines un nuevo método en C#, sigues la sintaxis:

```csharp
static void NombreDelMetodo()
{
    // Código del método
}
```

Este formato define un método que no devuelve ningún valor (void). Puedes llamar a este método en otro lugar simplemente utilizando su nombre, por ejemplo:


```csharp
NombreDelMetodo();
```

## Asignación directa de variables en un método

En C#, puedes asignar valores directamente a las variables al definir un método. Por ejemplo:

```csharp
static void sumaNumeros(int num1, int num2)
```

Cuando utilizas este formato, al llamar al método, debes pasar las variables con sus tipos para evitar errores. Por ejemplo:

```csharp
sumaNumeros(7, 9);
```

## Interpolación de cadenas

La interpolación de cadenas te permite imprimir de manera más directa y formateada utilizando el símbolo $ antes de las comillas. Esto te permite realizar operaciones dentro de corchetes. Por ejemplo:

```csharp
System.Console.WriteLine($"La suma de los números es: {num1 + num2}");	
```

## Uso de static void antes de un método

El modificador static indica que el método pertenece a la clase en lugar de a una instancia específica de la clase. void indica que el método no devuelve ningún valor. Cuando un método tiene static void, significa que es un método estático que no devuelve nada.

## Uso de static int para devolver un valor entero

Por otro lado, si deseas que un método devuelva un valor entero, puedes definirlo como static int, como en el siguiente ejemplo:

```csharp
static int sumaNumeros(int num1, int num2)
{
    return num1 + num2;
}	
```

Para usar este método y mostrar el resultado en la consola, lo llamarías de la siguiente manera:


```csharp
System.Console.WriteLine(sumaNumeros(7, 9)); 
```

## Tres formas de hacer un método para operaciones básicas

### Utilizando una expresión lambda:

Solo cuando tiene una instruccion podemos hacer esto

```csharp
static int sumaNumeros(int num1, int num2) => num1 + num2;
```

### Utilizando un método con declaración de retorno explícito:

```csharp
static double dividirNmeros(double num1, int num2)
{
    return num1 / num2;
}
```

###  Utilizando un método con declaración de retorno explícito y asignación de una variable:

```csharp
static int multiplicarNumeros(int num1, int num2)
{
    int resultado;
    resultado = num1 * num2;
    return resultado;
}
```

Cada uno de estos métodos realiza una operación matemática básica (suma, división y multiplicación) y devuelve el resultado.


