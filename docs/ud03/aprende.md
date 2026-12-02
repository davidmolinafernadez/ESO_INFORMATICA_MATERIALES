# Explicaciones para clase · Scratch avanzado y creación de videojuegos

!!! question "Pregunta guía"
    ¿Cómo podemos aplicar scratch avanzado y creación de videojuegos para crear un producto útil, seguro y comprobable?

## Antes de empezar

Al finalizar la explicación debes poder **definir**, **aplicar**, **comprobar** y **explicar con tus palabras** las ideas de esta unidad. El profesor puede proyectar esta página en **Modo clase** y avanzar apartado por apartado.

## Vídeo explicativo

**[Mi primer juego · MakeCode Arcade](https://www.youtube.com/watch?v=5ZuBj4zjwe4)** · OBO We Teach Robotics · En español.

Refuerza los apartados 1, 2 y 3: crear un personaje, moverlo y sumar puntos al recoger comida. Los conceptos de eventos y variables se aplican aquí con bloques de MakeCode Arcade.

**Cómo verlo:** Visualización completa, unos 5 minutos. Pausa en 1:50 para identificar la comida y en 3:36 para explicar qué debe ocurrir al tocarla.

<div class="lesson-video">
  <iframe src="https://www.youtube-nocookie.com/embed/5ZuBj4zjwe4" title="Mi primer juego · MakeCode Arcade" loading="lazy" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>
</div>

[Abrir el vídeo en su página original](https://www.youtube.com/watch?v=5ZuBj4zjwe4) si el reproductor no carga.

**Antes de verlo:** ¿Qué debe cambiar en el juego cuando el personaje recoge un objeto?

**Después del vídeo, comprueba que lo has entendido:**

1. ¿Qué bloques permiten controlar al protagonista?
2. ¿Qué evento detecta el contacto con la comida?
3. ¿Qué dato representa los puntos y cuándo cambia?

!!! example "Del vídeo a la práctica"
    Crea una versión con un personaje y un objeto que dé puntos. Cambia la cantidad de puntos que se obtiene y comprueba el resultado en el simulador. Explica qué bloque has modificado.

## Guía visual para programar en Scratch

En esta unidad construimos **Croqueta Cósmica**, con Kroki como protagonista. Consulta [las actividades con colores, bloques y pistas](actividades.md#antes-de-arrastrar-bloques) antes de empezar. El vídeo anterior es un refuerzo de conceptos en MakeCode Arcade; sus bloques y menús son diferentes. Las actividades y el proyecto se realizan en **Scratch**.

## 1. Diseño del juego

### Idea clave

Mecánicas, objetivo, reglas, dificultad y respuesta al jugador se describen antes de programar. Un prototipo prueba la idea central con pocos elementos.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Crea proyecto y escribe en papel jugador, objetivo y derrota
    2. Programa solo el movimiento y comprueba que responde

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Diseño del juego» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 2. Eventos y comunicación

### Idea clave

Teclado, clics, mensajes y eventos propios coordinan objetos sin mezclar todos los guiones. Cada evento tiene una responsabilidad reconocible.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Añade una bandera amarilla y un bucle naranja con un sensor celeste de tecla o contacto
    2. Cada evento debe producir un único cambio visible

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Eventos y comunicación» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 3. Estado y variables

### Idea clave

Puntuación, vidas, nivel y tiempo representan el estado. Las variables globales y de objeto se eligen según quién necesita el dato.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Crea puntos y vidas; fija ambos al inicio
    2. Provoca una colisión y observa qué variable cambia

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Estado y variables» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 4. Control y operadores

### Idea clave

Condiciones anidadas, bucles y operadores permiten reglas más complejas. Se evita duplicar código creando bloques propios con parámetros.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Añade condición verde Puntos > 4 y Nivel = 1 para enviar nuevo_nivel
    2. Prueba 4, 5 y 6 para comprobar el límite

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Control y operadores» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 5. Clones y niveles

### Idea clave

Los clones generan enemigos u objetos reutilizables. Los niveles modifican velocidad, cantidad o reglas de forma gradual y comprobable.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Crea el bloque rosa crear enemigo con crear clon de mí mismo; llámalo al inicio y al recibir nuevo_nivel
    2. El original queda oculto; al comenzar como clon se muestra cada copia

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Clones y niveles» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 6. Pruebas y equilibrio

### Idea clave

Una tabla registra caso, resultado esperado, resultado real y corrección. Probar con otras personas revela dificultades y errores que el autor no ve.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Juega tres veces y registra fallo, causa y cambio
    2. Repite la prueba después de corregir

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Pruebas y equilibrio» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 7. Publicación responsable

### Idea clave

Instrucciones, controles, créditos y licencia acompañan al juego. Se evita contenido ofensivo, datos personales o mecánicas manipuladoras.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → Scratch → Crear

    1. Guarda una copia .sb3 con Archivo → Guardar en tu ordenador; si publicas un enlace, revisa instrucciones y créditos
    2. Abre el enlace en ventana privada antes de Aules

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Publicación responsable» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## Cierre de la explicación

1. Resume tres ideas esenciales sin consultar la pantalla.
2. Relaciona dos apartados de la unidad.
3. Explica un error que ahora sabrías evitar.
4. Anticipa qué contenido necesitarás en las actividades y en el proyecto.

!!! success "Salida de clase"
    Escribe una idea aprendida, una duda concreta y una aplicación posible. Esta respuesta permite decidir qué debe repasarse antes de continuar.
