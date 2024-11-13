<h1 align="center">Extinct Spirit</h1>

<div align="center">
  <p>GAME DESIGN DOCUMENT</p>
  <sub>Por TurboButa Team</sub>
</div>

---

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
  - [Diseño](#diseño)
- [Audio](#audio)
  - [Música](#música)
  - [Efectos de sonido](#efectos-de-sonido)
- [Game Experience\*](#game-experience)
  - [UI\*](#ui)
  - [Controles](#controles)
    - [Ratón](#ratón)
    - [Mando](#mando)

---

## Introducción

### Resumen del juego

Juego de memoria sobre salvar animales en peligro de extinción usando su espíritu contra criaturas hechizadas.

### Inspiración

#### Inscryption



Inscryption dibuja esa idea principal de un juego de cartas que no es terrorífico en sí, pero genera cierta tensión al jugador. También, las cartas con animales que tienen habilidades bastante similares.

![Inscryption Gameplay](https://platform.polygon.com/wp-content/uploads/sites/2/2024/10/inscryption.jpg)

#### Undertale

El concepto que cogemos de Undertale es básicamente el de ocupar media pantalla sólo para el factor narrativo de estar viendo al boss pelear con nosotros y dialogar con él.

![Undertale Gameplay](https://www.rpg-o-mania.com/layout/covfefe/battlesystems/semi-action/undertale.png)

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

TODO: Añadir imagenes

#### Parejas

Para poder tomar una acción, dos cartas iguales deben ser escogidas. Si se escogen dos cartas sin ser pareja, se pierde el turno.

![Ejemplo de cartas](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/cartas.gif)

#### Barras de vida

El objetivo del jugador es acabar con la del boss, sin que la suya llegue a 0. El jugador usará esta vida como recurso para poder descubrir el tablero.

#### Combat log

El combat log, que usualmente informará de lo que ocurre en combate, cuando el jugador esté buscando una pareja, dará una pista sobre el siguiente movimiento del boss, para que el jugador pueda planear.

### Mecánicas secundarias

#### Cartas especiales

Hay dos cartas que no necesitan una pareja para ser activadas, una con un efecto bueno y otra malo.

#### Ataques especiales y cartas de boss

Cada boss tiene un ataque único con efectos distintos.
Cuando el jugador derrota al boss, este se convierte en una carta que aplica ese ataque.

#### Reinicio de tablero

Una vez el jugador haya hecho al menos tres parejas, podrá reiniciar el tablero de cartas.

## Arte

### Temática

La paleta centra como color de acento el rojo, y un negro y blanco no radical pero bastante llamativo, utilizando un beige para las cartas. La idea es tomar un estilo de fantasía oscura.

### Diseño

Media pantalla se usará para pistas visuales y narrativa, mientras que la otra mitad es la que contendrá el tablero. La idea es llevar un estilo muy natural, no sobrecargando de elementos innecesarios la pantalla del jugador.

## Audio

### Música

La música se presentará en ocasiones contadas, debido a que esto generará una tensión mayor al jugador. Esta debe ser tensa, y no especialmente animada, incluso llegando a ser levemente ominosa.

En otros casos, se utilizará sonido ambiental de bosque para mejorar la inversión del jugador en el mundo.

### Efectos de sonido

Para crear un sentimiento inmersivo los efectos de sonido son clave, pero estos deben encajar en el contexto (un bosque), y los que no lo hagan, ser sutiles/pocos. Sin embargo, es importante incluir estos sonidos como feedback al jugador de su progreso.

## Game Experience\*

### UI\*

### Controles

#### Ratón

Clicks

#### Mando

Joystick + X para seleccionar
