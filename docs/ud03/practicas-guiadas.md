# Prácticas guiadas con MakeCode Arcade

Estas prácticas trasladan la programación por bloques a [MakeCode Arcade](https://arcade.makecode.com/). Primero consigue que funcione la versión mínima; después personaliza solo lo indicado.

## AR3-1 · Nave, proyectil y asteroide

!!! example "Ejemplo de resultado"
    La nave dispara; el proyectil destruye un asteroide y suma un punto; un choque con la nave resta una vida.

1. Crea un proyecto llamado `AR3_1_ApellidoNombre`.
2. Crea una nave **Player** y muévela únicamente en vertical.
3. Al pulsar A, crea un proyectil hacia la derecha.
4. Crea un asteroide **Enemy** que aparezca por la derecha y avance hacia la izquierda.
5. Si el proyectil toca el asteroide, destruye ambos y suma un punto.
6. Si el asteroide toca la nave, resta una vida.
7. Prueba hasta conseguir tres puntos.

**Entrega:** enlace y captura con tres puntos.

### Rúbrica de AR3-1 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Juego funcional | 4 | La nave se mueve en vertical, dispara y los choques suman puntos o restan vidas correctamente. | Funcionan movimiento, disparo y colisiones con un fallo menor. | Falta alguna mecánica principal o las colisiones fallan. | No aporta evidencias que permitan valorar este criterio. |
| Tipos de sprites y eventos | 3 | Explica Player, Enemy, proyectil y los eventos de solapamiento. | Distingue los tipos y explica las colisiones básicas. | Confunde tipos o efectos de las colisiones. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas | 2 | Aporta captura con tres puntos y comprueba tanto acierto como pérdida de vida. | Aporta la captura con tres puntos y explica una colisión. | Solo muestra el juego sin evidencias suficientes de puntuación. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |



## AR3-2 · Laberinto con tilemap

!!! example "Ejemplo de resultado"
    El jugador recoge 5 objetos y solo entonces la meta muestra la pantalla de victoria.

1. Crea un proyecto nuevo y un sprite **Player**.
2. Diseña un mapa pequeño con paredes, suelo, cinco objetos y una meta.
3. Marca las paredes para que no puedan atravesarse.
4. Al recoger un objeto, destrúyelo y suma un punto.
5. Al llegar a la meta, gana solo si la puntuación es 5.
6. Añade un mensaje que avise si todavía falta algún objeto.
7. Prueba dos recorridos diferentes.

**Entrega:** enlace, captura del mapa y lista de las dos pruebas.

### Rúbrica de AR3-2 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Mapa y objetivo | 4 | Las paredes bloquean, los cinco objetos suman puntos y la meta solo permite ganar con cinco. | El laberinto y el objetivo funcionan con un fallo menor. | Se atraviesan paredes o se gana sin recoger todo. | No aporta evidencias que permitan valorar este criterio. |
| Condición de victoria | 3 | Explica la puntuación y las respuestas de la meta antes y después de recoger todo. | Explica la condición básica de victoria. | No relaciona puntuación y acceso a la victoria. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas | 2 | Documenta dos recorridos y comprueba la meta con objetos pendientes y con cinco recogidos. | Entrega dos recorridos con resultados. | Solo entrega un recorrido o no comprueba la meta. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |



## AR3-3 · Una función para crear enemigos

!!! example "Ejemplo de resultado"
    La función `crearEnemigo` contiene creación, posición y velocidad; un temporizador la llama cada dos segundos.

1. Abre una copia de AR3-1.
2. Crea una función llamada `crearEnemigo`.
3. Mueve dentro de la función los bloques que crean y desplazan el asteroide.
4. Llama a la función cada dos segundos.
5. Haz aleatoria la posición vertical del enemigo.
6. Comprueba que aparecen al menos cinco enemigos.
7. Explica en dos frases qué evita repetir la función.

**Entrega:** enlace y explicación en Aules.

### Rúbrica de AR3-3 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Función de enemigos | 4 | crearEnemigo crea, coloca y mueve enemigos; se ejecuta cada dos segundos con altura aleatoria. | La función y el temporizador funcionan con un fallo menor. | Faltan pasos dentro de la función o no se llama de forma periódica. | No aporta evidencias que permitan valorar este criterio. |
| Reutilización | 3 | Explica en dos frases qué código reúne y qué repetición evita la función. | Explica de forma básica para qué sirve la función. | Describe el juego sin explicar la reutilización. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas | 2 | Comprueba al menos cinco enemigos y registra periodicidad y variación de altura. | Comprueba al menos cinco enemigos con evidencia suficiente. | No acredita cinco apariciones o no comprueba la variación. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |



## AR3-4 · Prueba y mejora

!!! example "Ejemplo de resultado"
    `Problema: conserva puntos al reiniciar | Cambio: fijar puntos a 0 | Resultado: reinicia correctamente`.

1. Intercambia tu enlace con un compañero.
2. Juega durante dos minutos sin modificar el proyecto.
3. Anota un fallo, una dificultad y una mejora.
4. Recupera tu proyecto y corrige solo un problema.
5. Cambia el número de versión de `v01` a `v02`.
6. Comprueba que la corrección no rompe la puntuación ni las vidas.

**Entrega:** enlace v02 y tabla `problema - cambio - resultado`.

### Rúbrica de AR3-4 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Versión mejorada | 4 | Entrega v02 con una corrección relacionada con el fallo o dificultad detectados. | Entrega v02 con una mejora funcional y relación básica con la prueba. | El cambio no resuelve lo observado o falta la versión mejorada. | No aporta evidencias que permitan valorar este criterio. |
| Registro de revisión | 3 | Recoge fallo, dificultad y mejora del compañero y explica problema, cambio y resultado. | Entrega la tabla de problema, cambio y resultado con observaciones suficientes. | La tabla está incompleta o no identifica el problema. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas posteriores | 2 | Comprueba la corrección, la puntuación y las vidas y registra los resultados. | Comprueba la corrección y el funcionamiento general. | No vuelve a probar o solo afirma que funciona. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |


