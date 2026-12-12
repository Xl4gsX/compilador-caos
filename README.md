# Compilador Caos

Compilador para el lenguaje **Caos**, implementado con **JavaCC**. Cubre las fases de
análisis léxico, sintáctico y semántico, genera código intermedio (cuádruplas), lo
optimiza y produce código C equivalente. Incluye además rutinas de generación de
bytecode para la JVM (Jasmin).

## Características

- **Análisis léxico y sintáctico** con JavaCC (`Caos.jj`).
- **Análisis semántico**: tabla de símbolos, ámbitos, verificación de tipos,
  constantes y arreglos.
- **Manejo de errores** con mensajes descriptivos y sugerencias de corrección.
- **Código intermedio**: cuádruplas en `Orden.gci`.
- **Optimización**: plegado de constantes, propagación, reordenamiento global, etc.
  El resultado se escribe en `Orden_opt.gci`.
- **Generación de código C**: `programa.c`, listo para compilar con `gcc`.
- **Generación Jasmin** (bytecode JVM) incluida en el analizador.
- **Tipos**: `Int`, `String`, `Double`, `Float`, `Boolean`, `Vector`, `Matriz`.
- **Estructuras de control**: `if/else`, `while`, `do-while`, `for`, `switch`.
- **Entrada/salida**: `Leer`, `Escribir`, `Mostrar`.
- **Funciones** definidas por el usuario con parámetros y valor de retorno.

## Requisitos

- JDK 17 o superior (`java` y `javac`).
- [JavaCC](https://javacc.github.io/javacc/) 7.0.x (`javacc.jar`).
- `gcc` (opcional, para compilar el código C generado).

## Estructura

```text
.
├── Caos.jj              # Gramática y acciones semánticas (JavaCC)
├── ejemplos/            # Programas de ejemplo en lenguaje Caos
│   ├── prueba.txt
│   ├── prueba_control_flujo.txt
│   └── smart_system.txt
└── docs/                # Manual de usuario y manual técnico
```

## Compilación

1. Genera el analizador a partir de la gramática:

   ```bash
   java -Dfile.encoding=UTF-8 -cp javacc.jar javacc Caos.jj
   ```

2. Compila las clases generadas:

   ```bash
   javac -encoding UTF-8 *.java
   ```

## Uso

```bash
java Caos ejemplos/prueba.txt
```

Al ejecutarse se generan:

| Archivo         | Descripción                          |
| --------------- | ------------------------------------ |
| `Orden.gci`     | Código intermedio (cuádruplas)       |
| `Orden_opt.gci` | Código intermedio optimizado         |
| `programa.c`    | Código C equivalente                 |

Compila y ejecuta el C generado:

```bash
gcc -Wall programa.c -o programa
./programa        # En Windows: programa.exe
```

## Ejemplos

- `ejemplos/prueba.txt`: lectura de datos, suma y ciclo `while`.
- `ejemplos/prueba_control_flujo.txt`: `while`, `do-while`, `for` e `if/else`.
- `ejemplos/smart_system.txt`: funciones, vectores, matrices, `switch` y más.

## Documentación

- `docs/Manual_Usuario_Caos.pdf`
- `docs/Manual_Tecnico_Caos.pdf`

## Notas

- Si no se pasa un archivo como argumento, se usa `prueba.txt` por defecto.
- Los archivos generados por JavaCC y por el compilador están en `.gitignore`.
- En JDK 18+ la codificación por defecto es UTF-8. En JDK 17 conviene usar
  `-Dfile.encoding=UTF-8` al ejecutar JavaCC para leer correctamente los acentos.
- Si tu `javac` es más reciente que tu `java`, compila con `--release 17`
  (o la versión de tu JVM) para evitar `UnsupportedClassVersionError`.
