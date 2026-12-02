# PROY_UN3 · Croqueta Cósmica: rescate en la nevera galáctica

## Tu misión

Eres **Kroki**, una croqueta astronauta que se ha colado en la nevera de una nave alienígena. Tu mochila propulsora funciona con **quesitos de combustible**. Recógelos, esquiva los **brócolis mutantes** y consigue energía para escapar. Si pierdes las tres vidas, acabarás en el menú del día.

![Kroki, protagonista descargable de Croqueta Cósmica](../assets/croqueta_cosmica.png){ width="300" }

**[Descargar a Kroki en PNG transparente](../assets/croqueta_cosmica.png)** · En Scratch: **Elige un objeto → Subir objeto**. Empieza con un tamaño del 5 % y ajústalo para que mida aproximadamente 50–65 píxeles de alto.

## Así se juega

| Elemento | Regla |
|---|---|
| Controles | Las cuatro flechas mueven a Kroki. |
| Quesito amarillo | Al tocarlo ganas 1 punto y aparece en otro lugar. |
| Brócoli mutante | Al tocarlo pierdes 1 vida y vuelves a la zona de salida. |
| Nivel 1: Nevera orbital | Dos enemigos. Reúne 5 quesitos para abrir el congelador. |
| Nivel 2: Congelador del caos | Cuatro enemigos; cambia el fondo y añade movimiento suave a los brócolis. |
| Victoria | Consigue 10 puntos **totales** manteniendo al menos una vida. |
| Derrota | Llegas a 0 vidas. Mensaje sugerido: «¡Rebozado otra vez!». |
| Reinicio | Botón **Otra ronda** o bandera: vuelve al menú con 0 puntos, 3 vidas y nivel 1. |

**Los puntos se conservan al cambiar de nivel:** entras al nivel 2 con 5 y necesitas otros 5 para ganar. Si consigues 10 puntos y pierdes la última vida en el mismo instante, tiene prioridad la derrota.

![Mapa de pantallas y reglas de Croqueta Cósmica](../assets/proyecto_ud03_ejemplo.svg)

## Prepara el reparto

- **Kroki:** usa el personaje incluido o crea una croqueta propia con un detalle divertido. El casco y la mochila son decorativos; el movimiento lo programarás tú.
- **Quesito:** dibuja un triángulo amarillo con agujeros en el editor de disfraces. Evita hacerlo demasiado pequeño.
- **Brocoli:** dibuja un tronco, tres círculos verdes y unas cejas enfadadas. El original genera clones y se mantiene oculto.
- **Botones Jugar y Otra ronda:** dibuja rectángulos con sus nombres; deben ser objetos diferentes para detectar clics.
- **Fondos:** crea **Menu**, **Nevera**, **Congelador**, **Victoria** y **Derrota**. Escribe controles y objetivo en Menu; añade créditos a las pantallas finales.

Puedes personalizar la comida, las frases y los fondos. Mantén las reglas claras y usa tus colores o logotipo de la UD02 como firma del estudio de videojuegos. Este proyecto tiene una historia propia; **no necesitas convertirlo en una campaña de Expo TecnoJust**.

## Construye por fases

### 1. Una croqueta que responde

Parte de **ACT_UN3_4**, conserva una copia y revisa los guiones de [las actividades](actividades.md). Primero comprueba flechas y quesitos. Pista: **Movimiento, azul** para x e y; **Sensores, celeste** para teclas y contacto; **Control, naranja** para repetir y decidir.

### 2. Puntos, vidas y dos niveles

Mantén las variables globales `Puntos`, `Vidas` y `Nivel` de **Variables, naranja oscuro**. Reutiliza `nuevo_nivel`, los clones y el bloque rosa `crear enemigo` de ACT_UN3_3. Programa los brócolis clonados para que se muevan lentamente con `mover (2) pasos` y `si toca un borde, rebotar` dentro de `por siempre`. Si resulta imposible esquivarlos, baja a 1 paso o reduce su tamaño.

### 3. Menú y botón Jugar

Añade una variable `Estado` **para todos los objetos**. Guardará una palabra: `menu`, `jugando`, `victoria` o `derrota`. Cambia las partes que arrancaban el juego con la bandera para que se activen con el mensaje `iniciar_partida`.

| Dónde | Guion que debes preparar | Pista de color |
|---|---|---|
| Escenario | Bandera → dar a Estado el valor menu → Puntos 0, Vidas 3, Nivel 1 → cambiar fondo a Menu → enviar menu. | Amarillo, naranja oscuro y morado. |
| Botón Jugar | Al recibir menu → mostrar. Al hacer clic en este objeto → esconder → enviar iniciar_partida. | Eventos amarillo y Apariencia morado. |
| Escenario | Al recibir iniciar_partida → Estado jugando → Puntos 0, Vidas 3, Nivel 1 → fondo Nevera. | Variables naranja oscuro y Apariencia morado. |
| Kroki | Al recibir iniciar_partida → mostrar → posición inicial → bucle de movimiento, contacto y finales. | Amarillo, morado, azul y naranja. |
| Quesito | Al recibir iniciar_partida → mostrar → posición aleatoria → bucle de recogida. | Amarillo, morado, azul y naranja. |
| Brocoli original | Al recibir iniciar_partida → esconder → EsClon 0 → repetir 2 llamadas a crear enemigo. | Conserva el nacimiento de clones y el mensaje nuevo_nivel. |

**Importante:** elimina los antiguos bucles de juego que arrancaban con la bandera; conserva **un solo bucle** de juego por objeto. En Kroki y Quesito sustituye `por siempre` por `repetir hasta que <no <Estado = jugando>>` (**Control naranja**, **Operadores verde**, óvalo de **Variables**). No dupliques la inicialización de Puntos, Vidas y Nivel en varios objetos: en el proyecto final la realiza **Escenario**.

Al recibir `menu`, Kroki y Quesito se esconden. En la bandera de Brocoli conserva solo `esconder` y `EsClon = 0`; no crees enemigos antes de jugar. En la bandera de los botones usa `esconder` y `esperar (0.1) segundos` antes de comprobar Estado: si es menu, muestra solo Jugar. Así aparecen correctamente aunque el mensaje inicial llegue antes que otro guion de bandera.

### 4. Ganar y perder de verdad

En el bucle de Kroki, **después de comprobar el contacto**, sustituye el antiguo `detener [todos]` por estas reglas. Usa **si … entonces / si no**, de Control naranja, para que solo pueda ejecutarse un final:

1. **Si Vidas < 1:** da a `Estado` el valor `derrota` y envía `derrota`.
2. **Si no, si Puntos > 9:** da a `Estado` el valor `victoria` y envía `victoria`.
3. **Si no, si Puntos > 4 y Nivel = 1:** da a Nivel el valor 2 y envía `nuevo_nivel`, como en la actividad 3.

Los operadores verdes `>` y `<` evitan depender de un único valor exacto. En el **Escenario**, `al recibir [victoria]` cambia a fondo Victoria y `al recibir [derrota]` cambia a fondo Derrota (**Eventos amarillo → Apariencia morado**).

**Evita puntos después del final:** en Quesito la condición de recogida será `¿tocando Kroki? y Estado = jugando`. En Kroki aplica también `Estado = jugando` a la condición de daño. Al salir del bucle, Kroki y Quesito deben ejecutar `esconder`. Los clones usarán el mismo `repetir hasta que <no <Estado = jugando>>` para moverse y, al salir, `eliminar este clon` (**Control, naranja**).

**No uses detener todos al terminar:** los botones deben seguir respondiendo. Antes de probar el menú comprueba que has retirado ese bloque de ACT_UN3_2.

### 5. Otra ronda, sin restos de la anterior

En **Otra ronda**, programa bandera → esconder. Crea dos guiones amarillos: al recibir victoria → `esperar (1) segundos` → mostrar; y al recibir derrota → `esperar (1) segundos` → mostrar. Esa espera permite que terminen los bucles y se eliminen los clones.

Al hacer clic en Otra ronda → esconder → enviar `volver_menu`. En **Escenario**, al recibir volver_menu → Estado menu → Puntos 0, Vidas 3, Nivel 1 → fondo Menu → enviar menu. Ahora Jugar vuelve a mostrarse. Al pulsarlo se crea una partida nueva con dos enemigos, sin conservar clones anteriores.

!!! tip "Si el arranque se atasca"
    El mensaje `iniciar_partida` llega a varios objetos. Para que Kroki y Quesito entren en su bucle cuando Escenario ya ha puesto Estado en jugando, añade `esperar hasta que <Estado = jugando>` al principio de sus receptores. Haz lo mismo en Brocoli antes de crear clones. No añadas un segundo bucle bajo la bandera.

### 6. Dale personalidad

Añade un sonido corto al recoger un quesito y otro al recibir daño (**Sonido, rosa**). Escribe una frase propia de Kroki, por ejemplo «Houston, tenemos hambre». Mantén el texto legible y el contraste entre comida, enemigos y fondo. Una animación de dos disfraces o una estela del propulsor es una **ampliación**, no hace falta para entregar.

## Pruebas que debes entregar

Registra **esperado, observado, cambio y resultado tras repetir**. Si una prueba funciona a la primera, escribe «correcto» y justifica una mejora de diseño.

| Prueba | Resultado esperado |
|---|---|
| Bandera y menú | Solo se ve el menú y Jugar; no se mueve el juego detrás. |
| Inicio y recogida | Jugar inicia con 0 puntos, 3 vidas, nivel 1 y dos enemigos; cada quesito suma 1. |
| Cambio de nivel | Con 4 sigues en Nevera; con 5 pasas a Congelador y hay cuatro enemigos; con 6 no se crean más. |
| Victoria | Con 10 puntos y vidas disponibles aparece Victoria, se detiene el juego y aparece Otra ronda. |
| Derrota | Al perder la última vida aparece Derrota y no se siguen sumando puntos. |
| Otra ronda | Regresas al menú; Jugar crea una partida limpia con dos enemigos. Repite dos veces. |

## Entrega en Aules

Entrega en **3ESO-UD03-P01**:

- `PROY_UN3_ApellidoNombre.sb3`, abierto y comprobado después de descargarlo.
- `PROY_UN3_ApellidoNombre_PRUEBAS.pdf` con la tabla de las seis pruebas.
- Una captura del menú y otra del nivel 2.
- Créditos dentro del juego: imágenes, sonidos y ayuda recibida. Si usas a Kroki, indica «Personaje Kroki: recurso de aula generado con IA». Declara también tu propio uso de IA o que no la has utilizado.

## Puntuación (10 puntos)

| Se comprobará | Puntos |
|---|---:|
| Movimiento, recogida, vidas y dos niveles jugables | 4 |
| Mensajes, clones y bloque propio reutilizado | 2 |
| Personaje, instrucciones, menú y pantallas finales claros y cuidados | 2 |
| Pruebas, reinicio, créditos y entrega | 2 |

!!! success "Reto superado"
    Otra persona puede abrir tu archivo, entender el objetivo, jugar sin explicaciones tuyas y empezar una nueva ronda. ¡Kroki ya puede escapar de la cena alienígena!
