# Entre 0 y 10 🎄 — torneo familiar

Juego de pistas y escalas para dos equipos, con un mazo general de 100 preguntas originales. Funciona sin conexión y sin instalar nada.

## Jugar en Windows

1. Descarga o clona el repositorio. Si ya lo tienes, ejecuta `git pull origin main`.
2. Abre `index.html` con Chrome, Edge o Firefox.
3. Pulsa «Pantalla completa» si juegas en un televisor. La interfaz se adapta al ancho y la altura de la pantalla; en pantallas pequeñas puede desplazarse verticalmente para evitar ocultar contenido.

## Jugar con dos pantallas

1. Conecta el televisor o proyector al PC y, en Windows, pulsa `Win + P` → **Extender** (no Duplicar).
2. Abre `index.html` en el PC. Pulsa **📺 Proyección** arriba para abrir una ventana independiente y arrástrala a la pantalla grande.
3. Usa el botón de pantalla completa de la proyección (o F11 con esa ventana activa).
4. Mantén la ventana original en el PC. Ahí se sortea el número privado, se usa Espacio para ocultarlo y arrancar automáticamente el reloj, se controla el tiempo y se registra la respuesta.
5. La ventana proyectada se sincroniza automáticamente con la pregunta, la escala, el reloj de gran tamaño con barra de progreso, el marcador, las frases y el confeti de celebración. Al revelar, el reloj se transforma en una tarjeta central de puntos de la ronda (+5, +3, −1, etc.), y el equipo activo muestra también su ganancia o pérdida junto al total, incluso si se había ocultado el reloj. Puedes ocultar el reloj público desde el botón «Ocultar reloj» antes de entrar a pantalla completa, sin afectar el temporizador del control. No recibe ni muestra el número secreto hasta revelar la respuesta. El sonido se reproduce solo desde el control para evitar duplicarlo.

No abras una segunda copia de `index.html` manualmente: esa copia sería una partida independiente. Usa siempre la ventana que abre el botón Proyección. Si el navegador bloquea la ventana emergente, autorízala y vuelve a pulsar el botón. Ambas ventanas funcionan en el mismo navegador sin conexión.

## Reglas

- Escribe los nombres de los equipos directamente en el marcador.
- El equipo activo elige a quien dará la pista; todos los demás apartan la mirada ANTES de pulsar «Sacar número».
- El número secreto se sortea inmediatamente, sin confirmación intermedia. Quien da la pista lo memoriza y pulsa «Ocultar y jugar» o la barra espaciadora una vez que termine el sorteo.
- Da un ejemplo que corresponda a la escala, sin decir el número. Solo su equipo adivina y toca la escala.
- Pulsa «Revelar respuesta» para registrar el resultado automáticamente. El número elegido aparece en morado y el correcto en verde, con etiquetas claras.
- El siguiente turno pasa al equipo contrario. También se puede cambiar el equipo activo manualmente antes de sortear.

### Puntuación por ronda

| Distancia | Puntos |
|---:|---:|
| 0 | +5 |
| 1 | +3 |
| 2 | +1 |
| 3 | −1 |
| 4 | −2 |
| 5 | −3 |
| 6 | −4 |
| 7 | −5 |
| 8 | −6 |
| 9 | −7 |
| 10 | −8 |

Al revelar, el panel muestra en grande los puntos ganados o perdidos de esa ronda y el total actualizado del equipo. El marcador también identifica el cambio con una etiqueta de color. Aparece también una de 100 frases divertidas, repartidas en cinco niveles de distancia, incluidas 30 para distancia 1 y 30 para distancia 2. Se personalizan con el número elegido, el correcto, la distancia real y los puntos según la frase. No se repiten dentro de un nivel hasta agotar sus frases. La misma frase se muestra en control y proyección. Los puntos se registran una sola vez y se conservan hasta empezar la próxima ronda. El sistema nuevo se aplica a las rondas nuevas; los resultados registrados anteriormente no se recalculan.

El historial registra las rondas, el equipo, el número secreto, la respuesta y los puntos. Permite ajustes manuales de +1 o −1 y deshacer el último registro. El marcador y el historial se guardan localmente cuando el navegador lo permite. Al recargar, se prepara una pregunta nueva; no se mantiene el número secreto de una ronda en curso.

Al iniciar el temporizador suena un tic-tac continuo que acelera progresivamente durante los últimos diez segundos; al agotarse, un timbre de tres golpes. Se detiene con pausa, reinicio o revelación. El botón 🔊 Sonido permite silenciar los efectos sin afectar la cuenta atrás. Los efectos están incorporados al HTML y funcionan sin internet. El temporizador arranca automáticamente al ocultar el número (Espacio o botón), desde la duración elegida. Se puede pausar, reanudar o reiniciar manualmente. Se puede configurar de 5 a 600 segundos (60 por defecto). La duración se conserva entre rondas y se guarda localmente si el navegador lo permite. El mazo general no repite preguntas hasta agotarse. Cada número secreto se sortea de manera independiente, con la misma probabilidad para los 11 valores (0 a 10), usando Web Crypto con muestreo por rechazo cuando está disponible y Math.random como respaldo. Los números pueden repetirse. «Reiniciar partida» borra el marcador y el historial.

## Personalizar

El banco de preguntas está en la constante `groups` de `index.html`. Cada entrada contiene el enunciado, los extremos 0 y 10 y un emoji.
