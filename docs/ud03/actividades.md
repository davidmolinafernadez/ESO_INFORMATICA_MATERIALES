# Actividades · Scratch avanzado y creación de videojuegos

![Modelos terminados de las cuatro actividades de la UD03](../assets/actividades_ud03_ejemplos.svg)

Estas actividades construyen por partes **Croqueta Cósmica: rescate en la nevera galáctica**. El protagonista es **Kroki**, una croqueta astronauta que recoge quesitos de combustible y esquiva brócolis mutantes.

## Antes de arrastrar bloques

1. Abre [Scratch](https://scratch.mit.edu/) y pulsa **Crear**. Elige el idioma **Español** en el icono del globo.
2. Selecciona la pestaña **Código**. Debajo del escenario, pulsa el objeto que vas a programar: cada objeto tiene sus propios guiones.
3. Para incorporar al protagonista, descarga [Kroki con fondo transparente](../assets/croqueta_cosmica.png). En **Elige un objeto**, abre la opción **Subir objeto**, selecciona el PNG y renombra el objeto como **Kroki**. Ajusta su tamaño para que mida unos 50–65 píxeles de alto en el escenario; con esta imagen puedes empezar con un tamaño del **5 %**.
4. Dibuja un triángulo amarillo con agujeros y llámalo **Quesito**. Más adelante dibujarás un brócoli con cara de enfado y lo llamarás **Brocoli**. Estos nombres deben coincidir con los menús de los sensores.

![Kroki, la croqueta astronauta que puedes subir a Scratch](../assets/croqueta_cosmica.png){ width="260" }

### ¿De qué color es cada bloque?

| Categoría | Color habitual | ¿Para qué la usarás? |
|---|---|---|
| Movimiento | Azul | Posición, desplazamiento y rebote. |
| Apariencia | Morado | Mostrar, esconder, cambiar fondo y decir frases. |
| Eventos | Amarillo | Bandera verde, teclas y mensajes. |
| Control | Naranja | Bucles, condiciones, esperas, clones y detener. |
| Sensores | Azul claro / celeste | Detectar teclas y contacto entre objetos. |
| Operadores | Verde | Comparar números y combinar condiciones. |
| Variables | Naranja oscuro | Guardar y modificar Puntos, Vidas y Nivel. |
| Mis bloques | Rosa / fucsia | Crear y reutilizar una acción propia. |

**El nombre de la categoría te orienta aunque uses un modo de colores diferente.** Los bloques de Control y Variables se parecen de color: lee también la etiqueta de la categoría.

!!! tip "Cómo leer las imágenes"
    Las imágenes son **esquemas de bloques**, no capturas del editor. Se leen de arriba abajo. Los bloques dentro de una C se arrastran **dentro** del bucle o de la condición. Las piezas puntiagudas, como `¿tocando Kroki?`, encajan en el hueco de `si … entonces`. Los valores redondos, como `Puntos`, encajan en los operadores. Los guiones que aparecen separados se construyen por separado.

**Continúa el mismo juego entre actividades.** Antes de cada una, usa **Archivo → Guardar como copia** si has iniciado sesión, o descarga una copia desde **Archivo → Guardar en tu ordenador**. Conserva una versión por entrega.

Estas instrucciones están preparadas para quienes utilizan Scratch por primera vez. Lee **un paso cada vez**, construye ese fragmento y pruébalo antes de continuar.

| Código en Aules | Actividad |
|---|---|
| ACT_UN3_1 | Prototipo de una mecánica principal |
| ACT_UN3_2 | Sistema de vidas, puntos y reinicio |
| ACT_UN3_3 | Uso de mensajes, clones y bloque propio |
| ACT_UN3_4 | Sesión de pruebas con registro de mejoras |

## ACT_UN3_1 · Prototipo de una mecánica principal

### ¿Qué vas a hacer?

Vas a mover a **Kroki con las cuatro flechas**, recoger quesitos y sumar un punto por cada recogida. Construirás dos guiones, uno en Kroki y otro en Quesito.

!!! example "Ejemplo de resultado"
    Personaje que se mueve, recoge un objeto y aumenta la puntuación; todavía no necesita menú ni varios niveles.

### Pasos guiados

1. Prepara **Kroki** y **Quesito** como se explica al principio. Elige un fondo espacial sencillo. El escenario mide 480 × 360: x negativa queda a la izquierda; y negativa queda abajo.
2. En **Variables, naranja oscuro → Crear una variable**, crea `Puntos` **para todos los objetos** y marca su casilla para verla en pantalla.
3. Selecciona **Kroki**. Arrastra `al hacer clic en la bandera verde` de **Eventos, amarillo**. Debajo encaja `ir a x: (-180) y: (0)` de **Movimiento, azul** y `dar a [Puntos] el valor (0)` de **Variables, naranja oscuro**. Así cada partida empieza igual.
4. En ese mismo guion, añade `por siempre` de **Control, naranja**. Dentro coloca cuatro `si … entonces`, uno debajo de otro. En cada hueco introduce `¿tecla […] presionada?` de **Sensores, celeste**.
5. Completa las cuatro condiciones: derecha → `sumar a x (5)`; izquierda → `sumar a x (-5)`; arriba → `sumar a y (5)`; abajo → `sumar a y (-5)`. Los bloques de x e y están en **Movimiento, azul**. Primero prueba solo derecha; después añade las otras tres.
6. Selecciona **Quesito**. Construye otro guion: bandera → `ir a [posición aleatoria]` (**Movimiento, azul**) → `por siempre` (**Control, naranja**).
7. Dentro del bucle del quesito coloca `si <¿tocando [Kroki]?> entonces`: la C es de **Control, naranja**; el sensor es de **Sensores, celeste** y en su menú debes seleccionar **Kroki**. Dentro de la C añade `sumar a [Puntos] (1)` y después `ir a [posición aleatoria]`.
8. Debajo de ese movimiento, todavía dentro del `si`, añade `esperar (0.2) segundos` de **Control, naranja**. Evita varias recogidas instantáneas si el quesito reaparece sobre Kroki.
9. Comprueba: bandera → 0 puntos; mantén las flechas → movimiento; toca un quesito → suma 1 y cambia de sitio; vuelve a pulsar bandera → Kroki regresa al inicio y Puntos vuelve a 0.
10. Guarda como `ACT_UN3_1_ApellidoNombre_v01.sb3` desde **Archivo → Guardar en tu ordenador**. En Aules abre **ACT_UN3_1**, adjunta la copia y pulsa **Enviar tarea**. Si entregas un enlace, comprueba que el profesor puede abrirlo.

![ACT_UN3_1: bloques de movimiento de Kroki y recogida en Quesito](../assets/scratch_ud03_1_bloques.svg)

!!! tip "Si no sale"
    **No se mueve:** pulsa bandera y después haz clic en el escenario; comprueba que has programado a Kroki y que los cuatro `si` están dentro del `por siempre`. **Sube la puntuación sin parar:** mueve Quesito a otra posición dentro de la condición. **No detecta contacto:** revisa el nombre elegido en `¿tocando […]?`.

### ¿Qué debes entregar?

- El archivo o enlace creado.
- Capturas y resultados de las pruebas indicadas en los pasos.
- Si utilizaste IA, indica para qué y cómo revisaste el resultado.

### Rúbrica de ACT_UN3_1 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Mecánica y producto | 4 | El personaje se mueve, recoge el objeto y suma puntos de forma coherente. | La mecánica principal funciona con un fallo menor. | Solo funciona el movimiento o la recogida. | No aporta evidencias que permitan valorar este criterio. |
| Uso y explicación de bloques | 3 | Relaciona eventos, condición y variable y explica su función. | Utiliza los bloques esenciales y explica su función básica. | Confunde la condición o la variable y necesita ayuda para explicarlas. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas | 2 | Documenta inicio, acción y reinicio con resultado y una corrección o justificación. | Aporta evidencias de inicio, acción y reinicio. | Aporta una prueba aislada o sin resultado. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |

### Antes de enviar

- [ ] El nombre empieza por `ACT_UN3_1`.
- [ ] El archivo se abre o el enlace funciona.
- [ ] He realizado todos los pasos.
- [ ] Puedo explicar lo que he hecho.
- [ ] No aparecen datos personales.

## ACT_UN3_2 · Sistema de vidas, puntos y reinicio

### ¿Qué vas a hacer?

Vas a continuar tu juego: Kroki empieza con **3 vidas**, pierde una al tocar un brócoli y la partida termina al llegar a 0. La bandera reinicia todo.

!!! example "Ejemplo de resultado"
    Tres vidas al empezar, +1 punto al recoger y partida detenida al perder tres vidas y reinicio completo al pulsar la bandera.

### Pasos guiados

1. Abre tu **ACT_UN3_1** y guarda una copia como `ACT_UN3_2_ApellidoNombre_v01`. Conserva el movimiento y la recogida de quesitos.
2. Crea `Vidas` en **Variables, naranja oscuro**, **para todos los objetos**. En el guion de inicio de **Kroki**, después de poner Puntos a 0 y antes de `por siempre`, añade `dar a [Vidas] el valor (3)`.
3. Crea el objeto **Brocoli**, dibujando un tronco y una copa verde con ojos enfadados. Reduce su tamaño hasta unos 45 píxeles. En Brocoli programa bandera → `ir a x: (40) y: (0)`. En esta actividad permanece quieto para que puedas probar las colisiones.
4. Selecciona **Kroki** y, dentro de su `por siempre`, debajo de los cuatro controles, coloca `si <¿tocando [Brocoli]?> entonces`. Busca la C en **Control, naranja** y el sensor en **Sensores, celeste**.
5. Dentro de esa condición encaja, por este orden: `sumar a [Vidas] (-1)` (**Variables, naranja oscuro**) → `ir a x: (-180) y: (0)` (**Movimiento, azul**) → `esperar (0.8) segundos` (**Control, naranja**). El número **-1** resta una vida y volver al inicio separa a Kroki del peligro.
6. En el mismo bucle, **fuera** de la condición de contacto, añade otro `si … entonces`. En **Operadores, verde** toma `( ) = ( )`; arrastra el óvalo `Vidas` desde **Variables** al primer hueco y escribe **0** en el segundo.
7. Dentro de `si <Vidas = 0>` coloca `decir [¡Rebozado otra vez!] durante (2) segundos` (**Apariencia, morado**) y después `detener [todos]` (**Control, naranja**). Para volver a jugar pulsa la **bandera verde**; el botón de menú se añadirá en el proyecto final.
8. Realiza cuatro pruebas: recoger un quesito suma 1 punto; un choque cambia 3 vidas a 2; tres choques separados llevan a 0 y detienen el juego; la bandera devuelve Puntos a 0, Vidas a 3 y Kroki a su posición inicial.
9. Descarga el archivo `ACT_UN3_2_ApellidoNombre_v01.sb3` y envíalo en **ACT_UN3_2** de Aules con tus resultados de prueba.

![ACT_UN3_2: inicio, pérdida de una vida y condición de derrota](../assets/scratch_ud03_2_bloques.svg)

!!! tip "Si no sale"
    **Pierdes tres vidas de golpe:** comprueba que el regreso al inicio y la espera están dentro del contacto. **Vidas no vuelve a 3:** utiliza `dar a [Vidas] el valor (3)` bajo la bandera, antes del bucle; `sumar a [Vidas] (3)` acumula vidas. **No termina:** revisa que comparas Vidas con 0 y que has elegido `detener [todos]`.

### ¿Qué debes entregar?

- El archivo o enlace creado.
- Capturas y resultados de las pruebas indicadas en los pasos.
- Si utilizaste IA, indica para qué y cómo revisaste el resultado.

### Rúbrica de ACT_UN3_2 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Vidas, puntos y reinicio | 4 | Las vidas y los puntos cambian correctamente y el reinicio restablece el estado inicial. | Los tres elementos funcionan con un fallo menor. | Solo funciona parte del sistema o el reinicio conserva datos. | No aporta evidencias que permitan valorar este criterio. |
| Variables y condiciones | 3 | Inicializa y actualiza variables y explica la condición de fin de partida. | Usa variables y condición de fin con explicación básica. | Confunde valores iniciales, cambios o condición de fin. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas | 2 | Documenta recogida, pérdida de vidas, fin de partida y reinicio con resultados. | Comprueba los cuatro casos con alguna evidencia incompleta. | Comprueba solo uno o dos casos. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |

### Antes de enviar

- [ ] El nombre empieza por `ACT_UN3_2`.
- [ ] El archivo se abre o el enlace funciona.
- [ ] He realizado todos los pasos.
- [ ] Puedo explicar lo que he hecho.
- [ ] No aparecen datos personales.

## ACT_UN3_3 · Uso de mensajes, clones y bloque propio

### ¿Qué vas a hacer?

Vas a poblar la nevera con **clones de Brocoli**, crear el bloque propio **crear enemigo** y enviar el mensaje **nuevo_nivel** al conseguir 5 puntos.

!!! example "Ejemplo de resultado"
    Al recoger 5 quesitos cambia el fondo, se pasa de dos a cuatro brócolis clonados y se reutiliza el bloque `crear enemigo` desde dos guiones.

### Pasos guiados

1. Abre **ACT_UN3_2**, guarda una copia como `ACT_UN3_3_ApellidoNombre_v01` y crea `Nivel` **para todos los objetos**. En el inicio de Kroki, antes del bucle, añade `dar a [Nivel] el valor (1)`. Crea dos fondos y renómbralos **Nevera** y **Congelador**.
2. Selecciona **Brocoli**. En **Mis bloques, rosa/fucsia → Crear un bloque**, escribe `crear enemigo`. Deja sin marcar «Ejecutar sin refrescar pantalla». Aparecerá la cabecera `definir crear enemigo`.
3. Bajo esa cabecera encaja `crear clon de [mí mismo]` de **Control, naranja**. Esta definición explica qué hace tu bloque; para ejecutarlo tendrás que arrastrar también una llamada `crear enemigo` desde Mis bloques.
4. Sustituye el guion de bandera de **Brocoli** por bandera → `esconder` (**Apariencia, morado**) → `repetir (2)` (**Control, naranja**). Dentro de repetir pon la llamada rosa `crear enemigo`. El original se queda oculto y crea dos copias.
5. En **Brocoli**, crea un guion separado con `al comenzar como clon` (**Control, naranja**). Debajo coloca `ir a [posición aleatoria]` (**Movimiento, azul**) → `mostrar` (**Apariencia, morado**). Para empezar deja los clones quietos; así pruebas primero que nacen bien.
6. En el mismo objeto crea otro guion: `al recibir [nuevo_nivel]` (**Eventos, amarillo**, menú → **Nuevo mensaje**) → `repetir (2)` → llamada rosa `crear enemigo`. El mensaje lo reciben también los clones: para que **solo el original** genere más, crea una variable `EsClon` **solo para este objeto**. En el inicio de Brocoli pon `dar a [EsClon] el valor (0)` antes de repetir; al comenzar como clon, pon `dar a [EsClon] el valor (1)` antes de mostrar. En el receptor del mensaje mete el repetir dentro de `si <EsClon = 0> entonces`. Has usado tu bloque propio desde **dos guiones diferentes**.
7. Selecciona **Escenario**. Programa bandera → `cambiar fondo a [Nevera]` (**Apariencia, morado**). Crea otro guion: `al recibir [nuevo_nivel]` → `cambiar fondo a [Congelador]`. Elige el mensaje existente, sin crear otro con un nombre parecido.
8. En el `por siempre` de **Kroki**, debajo de las comprobaciones anteriores, añade `si <<Puntos > 4> y <Nivel = 1>> entonces`. Necesitas el operador verde `y`, dos comparaciones verdes y los óvalos de Variables. Dentro pon primero `dar a [Nivel] el valor (2)` y después `enviar [nuevo_nivel]` (**Eventos, amarillo**). La condición de Nivel impide enviar el mensaje continuamente.
9. Comprueba: empiezas en Nevera con dos clones; al recoger el quinto quesito pasas a Congelador y aparecen dos clones más, **cuatro en total**. El contacto con los clones también se detecta con `¿tocando [Brocoli]?` en Kroki. Si algún clon aparece encima de Kroki o en el punto de reinicio, sepáralo; como mejora, en su guion de nacimiento repite `ir a [posición aleatoria]` hasta que `distancia a [Kroki] > 100` (Sensores celeste y Operadores verde).
10. Como ampliación, añade al final de `al comenzar como clon`: `apuntar en dirección (45)` → `por siempre` con `mover (2) pasos` y `si toca un borde, rebotar`, todos de **Movimiento, azul** salvo el bucle naranja. Prueba que se puede esquivar antes de subir la velocidad.
11. Guarda `ACT_UN3_3_ApellidoNombre_v01.sb3`. En Aules entrega en **ACT_UN3_3** el archivo y capturas del receptor, del guion de clon y de las **dos llamadas** a crear enemigo.

![ACT_UN3_3: definición del bloque propio, llamadas y mensajes](../assets/scratch_ud03_3_bloques.svg)

!!! tip "Si no sale"
    **Ves demasiados enemigos:** comprueba `EsClon` y `Nivel = 1`; los clones también reciben mensajes. **No aparece ninguno:** añade `mostrar` al comenzar como clon, después de marcar EsClon como 1. **El fondo no cambia:** revisa que emisor y receptor usan exactamente `nuevo_nivel`. **No encuentras tu bloque rosa:** selecciona Brocoli; los bloques propios pertenecen a su objeto.

### ¿Qué debes entregar?

- El archivo o enlace creado.
- Capturas y resultados de las pruebas indicadas en los pasos.
- Si utilizaste IA, indica para qué y cómo revisaste el resultado.

### Rúbrica de ACT_UN3_3 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Mensajes, clones y bloque propio | 4 | Integra los tres recursos y reutiliza el bloque propio desde dos lugares. | Los tres recursos funcionan con un fallo menor de integración. | Solo funciona uno o dos de los recursos. | No aporta evidencias que permitan valorar este criterio. |
| Organización y explicación | 3 | Explica qué coordina el mensaje, cómo actúan los clones y qué repetición evita el bloque. | Explica la función básica de los tres recursos. | Identifica recursos pero no explica cómo se relacionan. | No aporta evidencias que permitan valorar este criterio. |
| Pruebas | 2 | Muestra evidencias del mensaje, los clones y las dos llamadas al bloque, y justifica el resultado. | Comprueba los tres recursos con evidencias suficientes. | Solo muestra una parte del funcionamiento. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |

### Antes de enviar

- [ ] El nombre empieza por `ACT_UN3_3`.
- [ ] El archivo se abre o el enlace funciona.
- [ ] He realizado todos los pasos.
- [ ] Puedo explicar lo que he hecho.
- [ ] No aparecen datos personales.

## ACT_UN3_4 · Sesión de pruebas con registro de mejoras

### ¿Qué vas a hacer?

Vas a probar tu juego con una tabla, localizar fallos con ayuda de los colores y comprobar cada corrección.

!!! example "Ejemplo de resultado"
    Registro: `prueba 2 | al reiniciar conserva puntos | corregido al poner puntos a 0 | funciona`.

### Pasos guiados

1. Abre tu **ACT_UN3_3** y guarda una copia como `ACT_UN3_4_ApellidoNombre_v01`. Vas a revisar tu propio juego: no necesitas que el profesor te dé un archivo con errores.
2. Prepara una tabla como la de abajo. En cada prueba escribe primero qué **debería pasar**, después qué **ha pasado realmente**. Si funciona, registra «correcto» y no inventes un error.
3. Revisa **inicio**: bandera después de jugar → Puntos 0, Vidas 3, Nivel 1, fondo Nevera y dos clones. Pista: busca bajo la bandera los bloques de **Variables, naranja oscuro**; comprueba que están antes del bucle.
4. Revisa **movimiento y recogida**: prueba las cuatro flechas, recoge un quesito y comprueba que suma 1. Pista: los controles están en Kroki; la recogida está en Quesito. Revisa **Sensores, celeste** y **Movimiento, azul**.
5. Revisa **daño y derrota**: provoca tres contactos separados. Debe restar una vida por contacto y terminar al llegar a 0. Pista: revisa el -1 naranja oscuro, la separación azul y la comparación verde.
6. Revisa **cambio de nivel**: con 4 puntos sigues en nivel 1; con 5 cambias a nivel 2 y hay cuatro clones; con 6 sigues con cuatro. Pista: `Nivel = 1` evita repetir el mensaje amarillo.
7. Revisa **reinicio después de perder**: pulsa bandera y repite la prueba de inicio. Scratch elimina los clones anteriores al pulsar la bandera; el original debe volver a generar solo los dos iniciales.
8. Si encuentras un fallo, **cambia una sola cosa**, repite exactamente la prueba y registra la corrección. Si todo funciona, pide a un compañero que juegue y registra una mejora concreta: claridad de controles, tamaño de objetos o dificultad.
9. Entrega `ACT_UN3_4_ApellidoNombre_v01.sb3` y tu tabla de pruebas como PDF en **ACT_UN3_4** de Aules. Incluye una captura del guion que hayas corregido o mejorado.

| Prueba | Esperado | Observado | Causa / bloque revisado | Cambio | Resultado tras repetir |
|---|---|---|---|---|---|
| Ejemplo: reinicio | Puntos vuelve a 0 | Conserva 7 | Falta inicialización bajo bandera | Añadir dar a Puntos el valor 0 | Vuelve a 0: correcto |
| Inicio | 0 puntos, 3 vidas, nivel 1, dos clones | … | … | … | … |
| Movimiento y recogida | Cuatro flechas y +1 por quesito | … | … | … | … |
| Daño y derrota | Tres contactos → 0 vidas y fin | … | … | … | … |
| Cambio de nivel | 4 → nivel 1; 5 → nivel 2; cuatro clones | … | … | … | … |
| Reinicio tras derrota | Recupera todo el estado inicial | … | … | … | … |

![ACT_UN3_4: pistas por color para localizar un error](../assets/scratch_ud03_4_pistas.svg)

!!! tip "Una prueba que ayude a otra persona"
    Escribe «Al recoger el quinto quesito aparecen muchos brócolis; añadí Nivel = 1 a la condición; ahora aparecen cuatro». Evita frases como «no iba y ya va»: no permiten saber qué has comprobado.

### ¿Qué debes entregar?

- El archivo o enlace creado.
- La tabla con las cinco pruebas, sus resultados y una corrección o mejora comprobada.
- Si utilizaste IA, indica para qué y cómo revisaste el resultado.

### Rúbrica de ACT_UN3_4 · sobre 10 puntos

En cada criterio se elige un nivel: **Avanzado = 100 %**, **Adecuado = 75 %**, **En proceso = 50 %** e **Inicial = 0 %** de sus puntos. La nota es la suma de los cuatro criterios; máximo **10 puntos**. Ejemplo: nivel Adecuado en todo = 3 + 2,25 + 1,5 + 0,75 = **7,5**.

| Criterio | Máximo | Avanzado | Adecuado | En proceso | Inicial |
|---|---:|---|---|---|---|
| Registro de mejora | 4 | Entrega el proyecto corregido y un registro de error, causa, cambio y resultado coherentes. | Entrega la corrección y el registro con algún detalle incompleto. | Entrega solo el proyecto o un registro sin relación clara con el cambio. | No aporta evidencias que permitan valorar este criterio. |
| Método de depuración | 3 | Reproduce el fallo, compara lo esperado y lo observado y cambia una sola cosa cada vez. | Sigue el método y explica la corrección básica. | Hace cambios sin aislar la causa o sin explicar lo esperado. | No aporta evidencias que permitan valorar este criterio. |
| Comprobación posterior | 2 | Documenta el antes y el después y comprueba que inicio, juego y reinicio siguen funcionando. | Muestra que el fallo se ha resuelto con una prueba posterior. | Afirma que está corregido sin una comprobación suficiente. | No aporta evidencias que permitan valorar este criterio. |
| Entrega y responsabilidad | 1 | El archivo o enlace se abre, está identificado, protege datos y acredita recursos y uso de IA o declara que no la usó. | La entrega es accesible y responsable con una omisión menor de identificación o atribución. | Faltan varias indicaciones de entrega, fuentes o declaración de IA, o necesita corregir la privacidad. | No aporta evidencias que permitan valorar este criterio. |

### Antes de enviar

- [ ] El nombre empieza por `ACT_UN3_4`.
- [ ] El archivo se abre o el enlace funciona.
- [ ] He realizado todos los pasos.
- [ ] Puedo explicar lo que he hecho.
- [ ] No aparecen datos personales.

!!! info "Mecanografía"
    Una vez por semana se dedicarán entre cinco y diez minutos a mecanografía en forma de juego. Solo se entrega si el profesor lo indica.
