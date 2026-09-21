# PROY_UN4 · Contador inteligente para el estand

## Continuamos el proyecto

Ahora crearás en el simulador de **MakeCode micro:bit** un prototipo para contar visitantes y avisar cuando el estand alcance su capacidad máxima.

![Ejemplo del simulador y su lógica](../assets/proyecto_ud04_ejemplo.svg)

## Funcionamiento obligatorio

- Botón A: entra una persona y el contador aumenta.
- Botón B: sale una persona y el contador disminuye, pero nunca baja de 0.
- A+B: reinicia el contador después de confirmar.
- La pantalla muestra el número de personas.
- Con 8 o más personas muestra un aviso y un icono de alerta.

!!! example "Prueba esperada"
    Inicio `0` → pulsa A tres veces → muestra `3` → pulsa B → muestra `2` → alcanza `8` → aparece `AFORO COMPLETO` y un icono de alerta.

## Pasos

1. Abre MakeCode para micro:bit en Firefox y crea un proyecto nuevo.
2. Crea la variable `personas` y fíjala a 0 al iniciar.
3. Programa A, B y A+B con las reglas anteriores.
4. Añade una condición para mostrar la alerta cuando `personas >= 8`.
5. Dibuja un esquema `entrada → proceso → salida`.
6. Completa cinco pruebas, incluidos `B con 0` y `A hasta 8`.
7. Corrige los fallos y descarga el archivo del proyecto.
8. Si hay placa física, pruébala; si no, la simulación es suficiente.

## Entrega en Aules

- archivo descargado de MakeCode (`.hex`);
- enlace compartido, si el profesor lo solicita;
- `PROY_UN4_ApellidoNombre_MEMORIA.pdf` con esquema, capturas y pruebas.

## Puntuación (10 puntos)

| Se comprobará | Puntos |
|---|---:|
| Los tres controles modifican bien el contador | 3 |
| La condición de aforo y el límite 0 funcionan | 3 |
| Esquema y cinco pruebas documentadas | 2 |
| Archivos y explicación completos | 2 |

!!! tip "Se reutilizará"
    En la UD05 diseñarás un asistente que explicará a los visitantes cómo funciona este prototipo.
