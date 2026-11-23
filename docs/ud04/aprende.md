# Explicaciones para clase · Micro:bit y sistemas físicos

!!! question "Pregunta guía"
    ¿Cómo podemos aplicar micro:bit y sistemas físicos para crear un producto útil, seguro y comprobable?

## Antes de empezar

Al finalizar la explicación debes poder **definir**, **aplicar**, **comprobar** y **explicar con tus palabras** las ideas de esta unidad. El profesor puede proyectar esta página en **Modo clase** y avanzar apartado por apartado.

## Vídeo explicativo

**[MICROBIT: PROGRAMAR](https://mediateca.educa.madrid.org/video/8btbmjrl48guikja)** · EducaMadrid · CP INF-PRI San Carlos · En español.

Refuerza los apartados 1 y 2: reconocer la placa, entrar en MakeCode y utilizar el simulador. Es un punto de partida para trabajar después entradas, salidas y condiciones.

**Cómo verlo:** Empieza por el tramo 0:00–3:40. Pausa al aparecer el simulador y localiza los elementos en tu propia pantalla. El resto del vídeo queda como apoyo para practicar.

<div class="lesson-video">
  <iframe src="https://mediateca.educa.madrid.org/video/8btbmjrl48guikja/fs" title="MICROBIT: PROGRAMAR" loading="lazy" allow="fullscreen; picture-in-picture" allowfullscreen></iframe>
</div>

[Abrir el vídeo en su página original](https://mediateca.educa.madrid.org/video/8btbmjrl48guikja) si el reproductor no carga.

**Antes de verlo:** ¿Qué diferencia hay entre el ordenador donde programas y la placa que ejecutará el programa?

**Después del vídeo, comprueba que lo has entendido:**

1. Identifica una entrada y una salida de la placa.
2. ¿Para qué sirve el simulador de MakeCode?
3. ¿Qué podrías comprobar sin disponer de una placa física?

!!! example "Del vídeo a la práctica"
    En MakeCode, programa que al pulsar A aparezca un corazón. Pruébalo en el simulador y anota entrada, acción y salida. Después cambia el icono y repite la prueba.

## 1. Microcontrolador

### Idea clave

Una micro:bit ejecuta un programa y conecta entradas y salidas. No sustituye a un ordenador general: está diseñada para controlar tareas concretas.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → makecode.microbit.org

    1. Crea proyecto y observa placa, botones, matriz LED y pines
    2. Pulsa A en el simulador y localiza la entrada

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Microcontrolador» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 2. MakeCode y simulador

### Idea clave

El simulador permite probar bloques sin placa física. Se compara simulación y dispositivo real, pues sensores y tiempos pueden comportarse de manera distinta.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → makecode.microbit.org

    1. Arrastra “al presionar botón A” y “mostrar icono”
    2. Pulsa A: el icono debe aparecer en la matriz

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «MakeCode y simulador» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 3. Entradas y salidas

### Idea clave

Botones, acelerómetro, luz o temperatura proporcionan entradas. Matriz LED, sonido y pines producen salidas. Cada lectura necesita una unidad y un rango.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → makecode.microbit.org

    1. Haz que A sume y B reste una variable
    2. Muestra el número después de cada pulsación

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Entradas y salidas» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 4. Eventos, variables y control

### Idea clave

Los eventos reaccionan a acciones. Variables almacenan medidas; condiciones y bucles deciden cuándo actuar. Se limita la frecuencia para no saturar lecturas.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → makecode.microbit.org

    1. Añade si contador >= 5 entonces mostrar tic
    2. Prueba 4, 5 y 6 en el simulador

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Eventos, variables y control» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 5. Diseño y pruebas

### Idea clave

Se define necesidad, usuario, entradas, salidas y condiciones. Se prueban valores normales, límites y fallos previsibles.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → makecode.microbit.org

    1. Escribe una necesidad y programa la versión mínima
    2. Completa una tabla con entrada, salida y resultado

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Diseño y pruebas» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## 6. Impacto y seguridad

### Idea clave

La robótica puede mejorar tareas, pero también recoger datos o automatizar decisiones. No se conectan componentes ni tensiones sin autorización.

!!! example "Demostración paso a paso en LliureX"
    **Abre:** Menú de aplicaciones → Internet → Firefox → makecode.microbit.org

    1. Comprueba que no se comparten nombres ni datos
    2. Explica qué ocurriría si el dispositivo recibe un valor inesperado

!!! tip "Pregunta al grupo"
    ¿Qué decisión tomarías al aplicar «Impacto y seguridad» y con qué evidencia demostrarías que funciona correctamente?

**Comprobación rápida:** explica el concepto en dos frases, propón un ejemplo diferente y señala una prueba que realizarías.

## Cierre de la explicación

1. Resume tres ideas esenciales sin consultar la pantalla.
2. Relaciona dos apartados de la unidad.
3. Explica un error que ahora sabrías evitar.
4. Anticipa qué contenido necesitarás en las actividades y en el proyecto.

!!! success "Salida de clase"
    Escribe una idea aprendida, una duda concreta y una aplicación posible. Esta respuesta permite decidir qué debe repasarse antes de continuar.
