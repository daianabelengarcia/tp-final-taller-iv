# Combinación

Jugar: https://daianabelengarcia.github.io/tp-final-taller-iv/

Trabajo final de Taller IV (2026).

Un juego corto y sin palabras en el subte de Buenos Aires.

Te bajás de la línea A y el tren de la H sale en 10 minutos. El recorrido es uno solo, de punta a punta, y en el camino pasan cosas que casi nadie mira: un documento en el piso, una persona durmiendo en un rincón, alguien que pregunta por la línea, un artista, alguien buscando en la basura, una pelea, un vendedor con su hijo, una persona que no puede usar el ascensor, una señora a la que no le anda la tarjeta y un niño que perdió a quien lo acompañaba. Además hay un pasillo recién trapeado y una fila en el molinete.

El reloj marca cuánto falta para que salga el tren de la H y solo baja cuando perdés tiempo: ayudar cuesta 2 minutos y resbalarte, 30 segundos. Si llega a 0, el tren se va justo cuando llegás al andén y el próximo viene en 5 minutos. Si llegás con tiempo de sobra, el tren está demorado.

## Cómo se juega

La estación se ve en baja resolución, como los carteles de LED del subte. Lo único nítido es el celular, que es lo que hoy se queda con nuestra atención. Cuando te frenás a mirar a alguien, esa persona gana definición y se entiende qué necesita; si seguís de largo, se vuelve a deshacer entre la gente. A medida que aprendés a mirar, ofrecer, acompañar, convocar y hacer cosas junto a otros, toda la estación se ve más nítida; si ignorás, se borronea.

## Controles

- Flechas o clic para caminar.
- Quedate quieto cerca de alguien (o dejá el cursor encima) para mirarlo.
- M abre la mochila y B la billetera (también con los botones de abajo a la izquierda). Dar es siempre el mismo gesto: arrastrá lo que necesites hasta la persona y soltalo. Con teclado: flechas para elegir, espacio para tomar, flechas para mover y espacio para soltar. La SUBE se apoya en el lector.
- Espacio o clic para hablarle a alguien o pedirle que se sume.
- En la máquina de café, el kiosco, el puesto de medias y el intercomunicador: flechas o clic para elegir, espacio para confirmar y pagar. Si te chocan con el café en la mano se derrama, y al tercer golpe se vuelca.
- Con el artista, apretá la flecha de cada paso cuando llega a la línea.
- Si alguien tropieza, espacio cerca para ayudarlo a levantarse (no cuesta tiempo).
- En el plano, elegí el destino y seguí el camino con el mouse o con las flechas.
- En la escalera, subí tu mano (arrastrando hacia arriba o con la flecha) a la par de las demás.
- Escape cierra lo que esté abierto o pone pausa (también P o el botón de pausa).
- R vuelve a empezar desde la pausa o el final.

## Créditos

- Idea, mecánica y selección de sonidos: Daiana García.
- Pixel art, programación y GUI hechos con Claude.
- Tipografías Silkscreen y VT323 (SIL Open Font License, ver `assets/fonts`).
- Preact (licencia MIT, ver `vendor/PREACT-LICENSE`).

El sitio es estático: `index.html` carga las pantallas de `dc/` con un intérprete chico (`runtime.js`). Necesita un servidor web (GitHub Pages, o `python3 -m http.server` en la carpeta): abriendo el archivo directo desde la computadora no carga.

## Cómo se arma

`build.py` toma las pantallas del canvas de Claude Design y sus recursos y genera `dc/`, `assets/` y `vendor/`. Necesita la carpeta de trabajo original (con `gui/project`, `blobs/` y `npm/`), así que no se puede correr solo desde este repositorio; para jugar o publicar alcanza con los archivos que ya están acá.
