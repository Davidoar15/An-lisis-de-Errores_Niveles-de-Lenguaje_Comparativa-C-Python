# Niveles de Lenguaje (Python)

## Código Ejemplo (levels.py)

```
mensaje = "Hello World"

def main():
    print(mensaje)

main()
```

## Errores a Nivel Léxico:

* Ejemplo (lexical_error.py)

```
mensa;e = Hello World"

d3f main()
print(mensa;e + 5)

main()
```

### Lista de Errores:

- `mensa;e`: identificador (nombre variable) inválido.
- `"Hello World;`: string mal formado, falta apertura de las comillas dobles.
- `d3f`: palabra/token inválido. No es una Keyword de Python.
- `printf(mensa;e)`: identificador inválido.

## Errores a Nivel Sintáctico:

* Ejemplo (sintax_error.c)

```
mensaje = "Hello World"

def main()
print(mensaje + 5)

main()
```

### Lista de Errores:

- Falta de `:` en la definición de la función `main`.
- Falta de indentación en el cuerpo de la función.

## Errores a Nivel Semántico:

* Ejemplo (semantic_error.c)

```
mensaje = "Hello World"

def main():
    print(mensaje + 5)

main()
```

### Lista de Errores:

- En tiempo de ejecución, Python evalúa `mensaje + 5`. `"Hello World"` es un `str` y `5` es un `int`. No existe la operación concatenar string con un entero en Python (No de esa forma al menos).

## Análisis Pragmático

El programa cumple la intención de comunicación. Imprimir un mensaje/saludo sencillo.
