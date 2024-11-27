<h1 align="center">Extinct Spirit</h1>

<div align="center">
  <p>GAME DESIGN DOCUMENT</p>
  <sub>Por TurboButa Team</sub>
</div>

---

<details>
  <summary>Tabla de contenidos</summary>

- [Introducción](#introducción)
  - [Resumen del juego](#resumen-del-juego)
  - [Inspiración](#inspiración)
    - [Inscryption](#inscryption)
    - [Undertale](#undertale)
  - [Experiencia de jugador](#experiencia-de-jugador)
  - [Plataforma](#plataforma)
  - [Software de desarrollo](#software-de-desarrollo)
  - [Género](#género)
  - [Audiencia objetivo](#audiencia-objetivo)
- [Concepto](#concepto)
  - [Resumen de Gameplay](#resumen-de-gameplay)
  - [Temática (Everyone is useful, go on with what you have)](#temática-everyone-is-useful-go-on-with-what-you-have)
  - [Mecánicas principales](#mecánicas-principales)
    - [Parejas](#parejas)
    - [Barras de vida](#barras-de-vida)
    - [Combat log](#combat-log)
  - [Mecánicas secundarias](#mecánicas-secundarias)
    - [Cartas especiales](#cartas-especiales)
    - [Ataques especiales y cartas de boss](#ataques-especiales-y-cartas-de-boss)
    - [Reinicio de tablero](#reinicio-de-tablero)
- [Arte](#arte)
  - [Temática](#temática)
  - [Interfaz](#interfaz)
- [Audio](#audio)
  - [Música](#música)
  - [Efectos de sonido](#efectos-de-sonido)
- [Experiencia de juego](#experiencia-de-juego)
  - [UI](#ui)
  - [Controles](#controles)
    - [Ratón](#ratón)
    - [Mando](#mando)

</details>

---

## Introducción

### Resumen del juego

Juego de memoria sobre salvar animales en peligro de extinción usando su espíritu contra criaturas hechizadas.

### Inspiración

#### Inscryption

Inscryption dibuja esa idea principal de un juego de cartas que no es terrorífico en sí, pero genera cierta tensión al jugador. También, las cartas con animales que tienen habilidades bastante similares.

> ![Inscryption Gameplay](https://platform.polygon.com/wp-content/uploads/sites/2/2024/10/inscryption.jpg)
>
> Source: [IGDB](https://www.igdb.com/games/inscryption/screenshots)

#### Undertale

El concepto que cogemos de Undertale es básicamente el de ocupar media pantalla sólo para el factor narrativo de estar viendo al boss pelear con nosotros y dialogar con él.

> ![Undertale Gameplay](https://www.rpg-o-mania.com/layout/covfefe/battlesystems/semi-action/undertale.png)
>
> Source: [RPG-O-Mania](https://www.rpg-o-mania.com/coverage_battlesystems_undertale.php)

### Experiencia de jugador

Durante cualquiera de las 3 boss fights, el jugador deberá buscar dos cartas iguales para poder realizar una acción contra el boss, perdiendo el turno si falla. El objetivo es terminar con la vida del boss, haciendo uso de las mecánicas que el jugador encuentre presente en el tablero.

### Plataforma

El juego se podrá jugar desde la web en Itch.io, o descargar para Windows, Mac o Linux.

### Software de desarrollo

- Godot 4.3
- Affinity Designer para gráficos
- Ableton y Audacity para toda la música y SFX

### Género

Singleplayer, puzzle, cards

### Audiencia objetivo

Siendo un juego de Game Jam, los jugadores del juego serán principalmente otros desarrolladores, aunque el juego está enfocado para ser jugado por cualquier tipo de persona que esté mínimamente familiarizada con los ordenadores, y no para jugadores dedicados del género de cartas ya que es uno más casual.

## Concepto

### Resumen de Gameplay

El jugador escoge dos cartas de un tablero, y si selecciona dos iguales, se realiza el efecto de la carta, si no pierde el turno. El objetivo es, mediante cartas de ataque, bajar la vida del boss a 0 antes de que él baje la nuestra, para lo que utilizaremos cartas de defensa.

### Temática (Everyone is useful, go on with what you have)

Interpretación “Utilidad” - El jugador debe utilizar lo que controle y pueda, no lo que quiera

Las cartas de ataque en este juego no son la única y principal forma de avanzar, ya que no siempre estarán disponibles o sabremos dónde están. Por ello, debemos utilizar toda carta que encontremos, con la misma prioridad que el resto. Cada pareja que encontremos significa un progreso, incluso en caso de que lo único que queramos sea cambiar de tablero, por lo que todas las cartas son importantes.

### Mecánicas principales

#### Parejas

Para poder tomar una acción, dos cartas iguales deben ser escogidas. Si se escogen dos cartas sin ser pareja, se pierde el turno.

![Ejemplo de cartas](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/cartas.gif)

#### Barras de vida

El objetivo del jugador es acabar con la del boss, sin que la suya llegue a 0. El jugador usará esta vida como recurso para poder descubrir el tablero.

> ![Barra de vida de The Binding Of Isaac](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/barraDeVida.png)
>
> Source: [The Binding Of Isaac Better Boss Bar Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=834198360)

#### Combat log

El combat log, que usualmente informará de lo que ocurre en combate, cuando el jugador esté buscando una pareja, dará una pista sobre el siguiente movimiento del boss, para que el jugador pueda planear.

> ![Ejemplo de combat log Dota 2](https://i.redd.it/rul8j8xgkd001.png)
>
> Source: [Post de Reddit](https://www.reddit.com/r/pathofexile/comments/7fpb0d/wish_we_had_combat_log_like_this_to_explain_what/)

### Mecánicas secundarias

#### Cartas especiales

Hay dos cartas que no necesitan una pareja para ser activadas, una con un efecto bueno y otra malo.

> <img height="480" src="https://cardotaku.com/cdn/shop/files/deck-card-1-5.png" alt="Ejemplo carta buena"/><img height="480" src="https://commondatastorage.googleapis.com/images.pricecharting.com/7bf36fb67d1c043c7990cdc5bb25e39f604dd312d8f400590de887427ba50268/1600.jpg" alt="Ejemplo carta mala"/>
>
> Sources: [Card Otaku](https://cardotaku.com/es/products/pokemon-card-game-clf-025-032?_pos=3&_sid=29fe0c4b6&_ss=r), [Price Charting](https://www.pricecharting.com/game/pokemon-japanese-vstar-universe/darkness-energy-257)

#### Ataques especiales y cartas de boss

Cada boss tiene un ataque único con efectos distintos.
Cuando el jugador derrota al boss, este se convierte en una carta que aplica ese ataque.

> ![Ejemplo de carta especial con una ilustración de un animal e iconos que indican su efecto](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/cartas.png)
>
> Source: [RauloSpaasp en Reddit](https://www.reddit.com/r/inscryption/comments/tb23hq/the_silent_lynx_part_17/)

#### Reinicio de tablero

Una vez el jugador haya hecho al menos tres parejas, podrá reiniciar el tablero de cartas.

> <img height="480" src="https://images.wikidexcdn.net/mwuploads/wikidex/thumb/b/bc/latest/20190730221013/Sello_Reinicio_%28Mentes_Unidas_206_TCG%29.png/640px-Sello_Reinicio_%28Mentes_Unidas_206_TCG%29.png" alt="Ejemplo carta reinicio"/>
>
> Source: [Wikidex](<https://www.wikidex.net/wiki/Sello_Reinicio_(TCG)>)

## Arte

### Temática

La paleta centra como color de acento el rojo, y un negro y blanco no radical pero bastante llamativo, utilizando un beige para las cartas.

<!-- Exported from Coolors.co - https://coolors.co/090909-ae2422-f2e2c7-ffffff -->

<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" viewBox="0 0 500 250" xml:space="preserve"><rect fill="#090909" x="0" y="0" width="125" height="220"/>,<rect fill="#ae2422" x="125" y="0" width="125" height="220"/>,<rect fill="#f2e2c7" x="250" y="0" width="125" height="220"/>,<rect fill="#ffffff" x="375" y="0" width="125" height="220"/><text x="10" y="235" font-family="Arial" font-size="6" alignment-baseline="middle" fill="#ae2422">Exported from Coolors.co</text><text x="490" y="235" font-family="Arial" font-size="6" alignment-baseline="middle" text-anchor="end" fill="#ae2422"> https://coolors.co/090909-ae2422-f2e2c7-ffffff </text>
</svg>

La idea es tomar un estilo de fantasía oscura.

> ![Ilustración con contraste de negro y rojo](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/page.jpeg)
>
> Source: [Stand Still Stand Silent Comic por Minna Sundberg](https://www.sssscomic.com/comic2.php?page=258)

### Interfaz

Media pantalla se usará para pistas visuales y narrativa, mientras que la otra mitad es la que contendrá el tablero. La idea es llevar un estilo muy natural, no sobrecargando de elementos innecesarios la pantalla del jugador.

![Boceto inicial de la interfaz](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/garabato.png)

## Audio

### Música

La música se presentará en ocasiones contadas, debido a que esto generará una tensión mayor al jugador. Esta debe ser tensa, y no especialmente animada, incluso llegando a ser levemente ominosa.

En otros casos, se utilizará sonido ambiental de bosque para mejorar la inversión del jugador en el mundo.

### Efectos de sonido

Para crear un sentimiento inmersivo los efectos de sonido son clave, pero estos deben encajar en el contexto (un bosque), y los que no lo hagan, ser sutiles/pocos. Sin embargo, es importante incluir estos sonidos como feedback al jugador de su progreso.

## Experiencia de juego

### UI

La interfaz de usuario se dividirá en dos partes, una para el tablero y el battlelog, y otra para el enemigo, la narrativa y las barras de vida. La idea es que el jugador vea al enemigo mientras lucha contra él.

### Controles

#### Ratón

Clicks

#### Mando

Joystick + X para seleccionar
