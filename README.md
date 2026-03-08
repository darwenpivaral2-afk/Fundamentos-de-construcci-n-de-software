Nombre del proyecto
ConversorDeMonedasC

Descripción

Este proyecto consiste en desarrollar una aplicación de consola en el lenguaje de programación C que permite convertir entre quetzales, dólares estadounidenses y euros.
El programa muestra un menú de opciones donde el usuario selecciona el tipo de conversión, ingresa una cantidad y el sistema calcula el valor equivalente usando tasas de cambio definidas en el programa.

El objetivo es practicar conceptos básicos de programación en C, como:

uso de variables

estructuras de control (switch)

entrada y salida de datos

compilación y ejecución de programas en consola.

Prerrequisitos (tecnologías a instalar)

Antes de ejecutar el proyecto debes tener instaladas las siguientes herramientas:

Visual Studio Code
Editor de código donde se desarrollará el programa.

GCC (GNU Compiler Collection)
Compilador necesario para compilar el código en C.

C/C++ Extension
Extensión que permite trabajar con C en Visual Studio Code.

Pasos para su ejecución en Visual Studio Code
1. Crear la carpeta del proyecto

Crear una carpeta llamada:

ConversorDeMonedasC
2. Crear el archivo del programa

Dentro de la carpeta crear el archivo:

conversor.c
3. Escribir el código del programa
#include <stdio.h>

int main() {
    int opcion;
    float cantidad, resultado;

    float quetzal_dolar = 0.13;
    float quetzal_euro = 0.12;
    float dolar_quetzal = 7.80;
    float dolar_euro = 0.92;
    float euro_quetzal = 8.50;
    float euro_dolar = 1.08;

    printf("=== CONVERSOR DE MONEDAS ===\n");
    printf("1. Quetzales a Dolares\n");
    printf("2. Quetzales a Euros\n");
    printf("3. Dolares a Quetzales\n");
    printf("4. Dolares a Euros\n");
    printf("5. Euros a Quetzales\n");
    printf("6. Euros a Dolares\n");
    printf("Seleccione una opcion: ");
    scanf("%d", &opcion);

    printf("Ingrese la cantidad: ");
    scanf("%f", &cantidad);

    switch(opcion) {
        case 1:
            resultado = cantidad * quetzal_dolar;
            printf("Resultado: %.2f Dolares\n", resultado);
            break;

        case 2:
            resultado = cantidad * quetzal_euro;
            printf("Resultado: %.2f Euros\n", resultado);
            break;

        case 3:
            resultado = cantidad * dolar_quetzal;
            printf("Resultado: %.2f Quetzales\n", resultado);
            break;

        case 4:
            resultado = cantidad * dolar_euro;
            printf("Resultado: %.2f Euros\n", resultado);
            break;

        case 5:
            resultado = cantidad * euro_quetzal;
            printf("Resultado: %.2f Quetzales\n", resultado);
            break;

        case 6:
            resultado = cantidad * euro_dolar;
            printf("Resultado: %.2f Dolares\n", resultado);
            break;

        default:
            printf("Opcion no valida\n");
    }

    return 0;
}
4. Compilar el programa

Abrir la terminal en Visual Studio Code y ejecutar:

gcc conversor.c -o conversor

Esto compila el programa y crea el archivo ejecutable.

5. Ejecutar el programa

En la terminal escribir:

Linux / Mac

Datos del Autor Darwen Correo: darwenpivaral2@gmail.com Carnet: 26002161
