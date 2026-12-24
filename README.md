# Entre 0 y 10 🎄

Un juego de pistas y escalas para toda la familia, con 100 preguntas originales en 10 categorías. Funciona sin conexión: HTML, CSS y JavaScript en un solo archivo.

## Jugar en Windows

1. Descarga o clona este repositorio.
2. Abre `index.html` con Chrome, Edge o Firefox (doble clic).
3. Activa «Pantalla completa» si lo vas a proyectar en un televisor.

No necesitas instalar Node.js, Python, dependencias ni iniciar un servidor.

## Reglas

1. El juego propone una pregunta aleatoria y una escala de 0 a 10.
2. Una persona pulsa «Sacar número secreto», pide a los demás que no miren y sortea un número.
3. Cuando lo memoriza, pulsa «Ocultar y jugar». Da una pista: un ejemplo que encaje en la escala.
4. La familia discute y selecciona el número que cree correcto.
5. Pulsa «Revelar respuesta». Exacto: 3 puntos; diferencia de 1: 2 puntos; diferencia de 2: 1 punto.
6. Cambia de persona y sigue con otra ronda.

Puedes filtrar preguntas por categoría, saltar una ronda o usar el temporizador opcional de 60 segundos. Las preguntas no se repiten hasta agotar la categoría seleccionada. El marcador se conserva mientras la pestaña permanezca abierta; recargar empieza una partida nueva.

## Personalizar

El banco de preguntas está en la constante `groups` en `index.html`. Cada entrada incluye el enunciado, los extremos 0 y 10 y un emoji. Puedes añadir nuevas categorías y preguntas ahí.
