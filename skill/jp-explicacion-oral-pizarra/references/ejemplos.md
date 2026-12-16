# Ejemplos del Método JP

Estos fragmentos son modelos del procedimiento, no sesiones completas predeterminadas. Ajustar términos, nivel, tiempo y objetivos a la solicitud.

## Hardware · ¿Por qué un disco hace lento el equipo?

Objetivo: distinguir el porcentaje de tiempo activo del disco de la tasa de transferencia e interpretar un indicio sin confundirlo con una prueba concluyente.

| Lo que digo | Lo que escribo o dibujo | Lo que pregunto |
|---|---|---|
| «Si el ordenador tarda en abrir una carpeta, no sabemos todavía cuál es el recurso que está limitando la tarea. Vamos a medir». | P1: izquierda, silueta de ordenador; debajo, «Tarea lenta». Arriba, «CPU / RAM / Disco». | «¿Qué recursos observaríais?» Esperar 5–10 s. Esperada: CPU, RAM, disco. Si señalan uno sin medir: «¿Qué dato necesitamos para afirmarlo?». |
| «El tiempo activo mide cuánto tiempo se dedica a atender solicitudes. No mide directamente cuántos MB por segundo se transfieren». | P2: en el centro dibujar disco y barra de actividad. Escribir «Tiempo activo (%)» y «Transferencia (MB/s)» en dos rótulos distintos. Dejar los valores pendientes. | «¿Podría estar muy ocupado transfiriendo pocos datos?» Esperada: sí; si hay solicitudes pequeñas y lentas, puede haber escasa transferencia. Si dice que siempre es mucha velocidad: «¿Son iguales las unidades?». |
| «Supongamos que en una tarea observamos 100 % de tiempo activo y 2 MB/s. Es un indicio, no un diagnóstico definitivo. Necesitamos observar también los procesos y el tiempo de respuesta». | P3: completar los valores; flecha azul desde «Tarea lenta» hacia «Medir». Escribir «Indicio ≠ diagnóstico». | «¿Qué dato adicional compararías al repetir la tarea?» Esperada: tiempo de respuesta, actividad de procesos o mediciones comparables en reposo y uso. Error probable: sustituir el disco sin comprobar. Orientar: «¿Qué medir o cambiar para verificarlo primero?». |

Transferencia: analizar otro registro con 20 % de actividad y CPU sostenida al 100 % durante la misma tarea; no concluir solo por el porcentaje. Cierre: «Observar → medir → comparar → comprobar».

## LibreOffice Calc · Referencia relativa al copiar fórmulas

Objetivo: predecir la fórmula de una fila al rellenarla hacia abajo y explicar por qué cambian las referencias relativas.

| Lo que digo | Lo que escribo o dibujo | Lo que pregunto |
|---|---|---|
| «Tenemos cantidad y precio de dos productos. Queremos calcular el importe de cada fila». | P1: tabla con A «Cantidad», B «Precio», C «Importe»; fila 2: 3, 10, vacío; fila 3: 2, 8, vacío. | «¿Qué operación representa el importe?» Esperada: multiplicar cantidad por precio. Error: sumar. «Si compro tres unidades de 10 euros, ¿cuántas veces pago 10?». |
| «En C2 escribo igual, A2, asterisco, B2. El igual indica el comienzo de la fórmula». | P2: en C2 escribir `=A2*B2`; en un lateral anotar «Resultado: 30». No escribir aún la fórmula de C3. Señalar la fila 2. | «Si copio la fórmula de C2 hacia C3, ¿qué referencias utilizará Calc?» Esperar 10 s. Esperada: A3 y B3. Error: A2 y B2. «¿Qué fila contiene los datos del segundo producto?». |
| «Como son referencias relativas, al bajar una fila se desplazan una fila. Calc calcula con los datos de la fila 3». | P3: trazar flecha C2 ↓ C3, escribir `=A3*B3`; anotar «Resultado: 16». En C2 y C3 de la tabla dejar los resultados visibles y poner las fórmulas en rótulos laterales para distinguir vista de celda y fórmula. | «¿Qué ocurriría en C4 al rellenar una fila más?» Esperada: `=A4*B4`; faltan datos para calcular un importe real. Error: mantener las referencias previas. «Cuenta los desplazamientos». |

Transferencia: cambiar cantidad y precio, pedir una nueva fórmula en otra fila. Diagnóstico: detectar `=A2+B2` o una referencia fijada mediante $ por error, solo si se ha explicado la diferencia. Pregunta de salida: «Explica por qué copiar la fórmula no significa copiar el número».

## Matemáticas · Ecuación lineal

Objetivo: resolver y comprobar una ecuación manteniendo la igualdad.

DIGO «Para conservar la igualdad, sumamos o restamos lo mismo en ambos miembros». TRAZO: escribir 2x + 3 = 11 y dos marcas bajo ambos términos. PREGUNTO «¿Qué operación elimina el +3 de la izquierda y qué debes hacer a la derecha?». ESCUCHO: esperar; respuesta esperada, restar 3 en ambos miembros. AJUSTO: escribir 2x + 3 − 3 = 11 − 3, después 2x = 8; preguntar antes de dividir ambos miembros por 2. Finalmente x = 4 y comprobación 2·4 + 3 = 11. Ante «pasa restando», pedir que justifiquen la operación equivalente sobre ambos miembros.
