# Explicaciones para clase · Introducción a Python

!!! question "Pregunta guía"
    ¿Cómo podemos aplicar introducción a python para crear un producto útil, seguro y comprobable?

## Antes de empezar

Al finalizar la explicación debes poder **definir**, **aplicar**, **comprobar** y **explicar con tus palabras** las ideas de esta unidad. El profesor puede proyectar esta página en **Modo clase** y avanzar apartado por apartado.

## Vídeo explicativo

**[Curso Python · Sintaxis básica I · Vídeo 3](https://www.youtube.com/watch?v=yppT6GPZMyo)** · Píldoras Informáticas · En español.

Refuerza el apartado 1 y la salida con print del apartado 3: primeras instrucciones, escritura del código y comentarios. Utiliza Thonny para reproducir los ejemplos de clase.

**Cómo verlo:** Mira la explicación inicial de la consola y las primeras instrucciones. Detén la reproducción cuando comience la instalación de Sublime Text: en el aula trabajamos con Thonny.

<div class="lesson-video">
  <iframe src="https://www.youtube-nocookie.com/embed/yppT6GPZMyo" title="Curso Python · Sintaxis básica I · Vídeo 3" loading="lazy" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>
</div>

[Abrir el vídeo en su página original](https://www.youtube.com/watch?v=yppT6GPZMyo) si el reproductor no carga.

**Antes de verlo:** ¿Qué esperas que aparezca al ejecutar print("Hola, clase")?

**Después del vídeo, comprueba que lo has entendido:**

1. ¿Qué función cumple print?
2. ¿Por qué deben estar entre comillas las palabras del saludo?
3. ¿Para qué sirve un comentario dentro del programa?

!!! example "Del vídeo a la práctica"
    En Thonny, escribe dos instrucciones print y un comentario que explique qué hace el programa. Ejecuta, cambia un mensaje y vuelve a probar. Quita un paréntesis, lee el error y corrígelo.

## 1. Programa y sintaxis

### Idea clave

Python ejecuta instrucciones escritas con reglas precisas. Los errores de sintaxis impiden ejecutar; los errores lógicos producen un resultado equivocado.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Archivo → Nuevo; escribe print("Hola") y pulsa Ejecutar
    2. La consola debe mostrar Hola sin texto rojo

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Programa y sintaxis» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 2. Variables y tipos

### Idea clave

Variables nombran valores. Texto, enteros, decimales y booleanos admiten operaciones distintas; convertir tipos permite procesar entradas del usuario.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Escribe edad = 14 y print(type(edad))
    2. Cambia 14 por "14" y observa que cambia el tipo

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Variables y tipos» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 3. Entrada, salida y operadores

### Idea clave

input recoge texto y print comunica resultados. Operadores aritméticos, de comparación y lógicos construyen expresiones que se prueban con ejemplos.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Usa input para pedir nombre y print para saludar
    2. Escribe Ana y comprueba el saludo en consola

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Entrada, salida y operadores» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 4. Condicionales

### Idea clave

if, elif y else seleccionan caminos. La indentación define bloques y una tabla de casos ayuda a comprobar todas las ramas.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Escribe un if con nota >= 5 y un else
    2. Prueba primero 4 y después 7

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Condicionales» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 5. Bucles

### Idea clave

for recorre secuencias y while repite mientras se cumple una condición. Toda repetición necesita progreso y una salida alcanzable.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Crea un bucle for que muestre 1, 2 y 3
    2. Cambia el límite y predice la salida antes de ejecutar

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Bucles» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 6. Funciones

### Idea clave

Una función agrupa una tarea, recibe parámetros y puede devolver un resultado. Reduce duplicación y facilita probar partes del programa.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Define saludar(nombre) y llámala dos veces
    2. La misma función debe mostrar dos nombres distintos

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Funciones» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 7. Depuración y documentación

### Idea clave

Mensajes de error, trazas y pruebas localizan fallos. Comentarios y nombres explican decisiones; no repiten literalmente cada instrucción.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Programación → Thonny

    1. Provoca un error quitando un paréntesis
    2. Lee la última línea roja, corrige y añade un comentario

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Depuración y documentación» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## Cierre de la explicación

1. Resume tres ideas esenciales sin consultar la pantalla.
2. Relaciona dos apartados de la unidad.
3. Explica un error que ahora sabrías evitar.
4. Anticipa qué contenido necesitarás en las actividades y en el proyecto.

!!! success "Salida de clase"
    Escribe una idea aprendida, una duda concreta y una aplicación posible. Esta respuesta permite decidir qué debe repasarse antes de continuar.
