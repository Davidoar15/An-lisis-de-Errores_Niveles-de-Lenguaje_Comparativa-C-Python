# Niveles de Lenguaje (C)

## Código Ejemplo (levels.c)

```
#include <stdio.h>

int main() {
    char mensaje[] = "Hello World";
    printf("%s", mensaje);
    return 0;
}
```

## Errores a Nivel Léxico:

* Ejemplo (lexicalError.c)

```
#include <stdio.h>

in5 main() {
    char mensa;e = "Hello World;
    printf(mensa;e)
    return 0
}
```

### Lista de Errores:

- `in5`: palabra inválida. No coincide con algún token conocido de C.
- `mensa;e`: identificador (nombre variable) interrumpido.
- `"Hello World;`: literal de string mal cerrado.
- `printf(mensa;e)`: identificador roto por ;.

## Errores a Nivel Sintáctico:

* Ejemplo (sintaxErrors.c)

```
#include <stdio.h>

int main() {
    char mensaje = "Hello World";
    printf(mensaje)
    return 0
}
```

### Lista de Errores:

- `printf(mensaje)`: falta de `;`.
- `return 0`: falta de `;`.

## Errores a Nivel Semántico:

* Ejemplo (semanticErrors.c)

```
#include <stdio.h>

int main() {
    char mensaje = "Hello World";
    printf(mensaje);
    return 0;
}
```

### Lista de Errores:

- Declarar mensaje como `char` en vez de `char[]` o `char *`.
- Uso indebido de printf: falta el agregar el formato con `"%s"` de primer parámetro.

## Análisis Pragmático

El programa cumple la intención de comunicación. Mostrar un saludo simple en la consola.
