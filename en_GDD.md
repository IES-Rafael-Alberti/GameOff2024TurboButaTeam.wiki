<h1 align="center">Extinct Spirit</h1>

<div align="center">
  <p> GAME DESIGN DOCUMENT </p>
  <sub>  By TurboButa Team</sub>
</div>

---

<details>
  <summary>Table of contents</summary>

- [Introduction](#introduction)
  - [Game Summary](#game-summary)
  - [Inspiration](#inspiration)
    - [Inscryption](#inscryption)
    - [Undertale](#undertale)
  - [Player experience](#player-experience)
  - [Plataform](#plataform)
  - [Development software](#development-software)
  - [Genre](#genre)
  - [Target audience](#target-audience)
- [Concept](#concept)
  - [Gameplay overview](#gameplay-overview)
  - [Theme Interpretation (Everyone is useful, go on with what you have)](#theme-interpretation-everyone-is-useful-go-on-with-what-you-have)
  - [Main Mechanics](#main-mechanics)
    - [Pairs](#pairs)
    - [Health bars](#health-bars)
    - [Combat log](#combat-log)
  - [Secondary Mechanics](#secondary-mechanics)
    - [Special Cards](#special-cards)
    - [Special attacks and boss cards](#special-attacks-and-boss-cards)
    - [Board reset](#board-reset)
- [Art](#art)
  - [Theme](#theme)
  - [Interface](#interface)
- [Audio](#audio)
  - [Music](#music)
  - [SFX](#sfx)
- [Game Experience](#game-experience)
  - [UI](#ui)
  - [Controles](#controles)
  - [Mouse](#mouse)
  - [Controller](#controller)

</details>

---

## Introduction

### Game Summary

Memory card game about saving endangered animals, using their spirit against bewitched creatures.

### Inspiration

#### Inscryption

Inscryption draws this general idea of a card game that’s not terrifying itself, but generates some tension for the player. Also, it also has animal cards with abilities.

> ![Inscryption Gameplay](https://images.igdb.com/igdb/image/upload/t_original/sc8lf0.jpg)
>
> Source: [IGDB](https://www.igdb.com/games/inscryption/screenshots)

#### Undertale

The undertale concept we pick is the one of using half of the script just for narrative purposes, and see it fighting us.

> ![Undertale Gameplay](https://www.rpg-o-mania.com/layout/covfefe/battlesystems/semi-action/undertale.png)
>
> Source: [RPG-O-Mania](https://www.rpg-o-mania.com/coverage_battlesystems_undertale.php)

### Player experience

During all 3 boss fights, the player must search two similar cards to take action on the boss, losing its turn if it misses. The objective is getting the boss’ health down to 0, using the mechanics found on the board.

### Plataform

The game will be playable on the web on Itch.io, or downloaded for Windows, Linux and Mac.

### Development software

- Godot 4.3
- Affinity Designer for Graphics
- Ableton and Audacity for music and SFX

### Genre

Singleplayer, puzzle, cards

### Target audience

Being a Game Jam game, the players will be mainly other devs, but the game itself is targeted to any public that’s slightly familiar with computers, and not for hardcore card game players, since it’s more casual.

## Concept

### Gameplay overview

The player picks two cards from a board. If you pick two similar ones, the card effect will be applied. If it’s not, you lose your turn. The objective is to deplete the boss’ health before he kills us, which we’ll be using the defensive cards for.

### Theme Interpretation (Everyone is useful, go on with what you have)

“Utility” Interpretation - The player should use what it finds, not what it wants.

Attack cards are not the only and main way of advancing, since they will not always be available or we’ll know where they are.
That’s why we should use every card we find, with the same priority as the rest. Any pair we find means progress, even if all we want is to change the board, that’s why all cards are important.

### Main Mechanics

#### Pairs

To be able to take an action,
Two equal cards have to be picked. If you don’t pick a pair, you lose your turn.

![Pair example](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/cartas.gif)

#### Health bars

The player’s objective is to get the boss bar to 0, without its own being depleted. The player must use its own health as a resource to discover the board.

> ![The Binding Of Isaac Health bar](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/barraDeVida.png)
>
> Source: [The Binding Of Isaac Better Boss Bar Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=834198360)

#### Combat log

The combat log will usually inform about what’s going on in combat, but when the player’s looking for a pair, it will give hints about the boss’ next move, so the player can plan in advance.

> ![Ejemplo de combat log en Dota 2](https://i.redd.it/rul8j8xgkd001.png)
>
> Source: [Post de reddit](https://www.reddit.com/r/pathofexile/comments/7fpb0d/wish_we_had_combat_log_like_this_to_explain_what/)

### Secondary Mechanics

#### Special Cards

There are two cards that don’t need a pair to be activated, with a good and bad effect.

> <img height="480" src="https://cardotaku.com/cdn/shop/files/deck-card-1-5.png" alt="Good card example"/><img height="480" src="https://commondatastorage.googleapis.com/images.pricecharting.com/7bf36fb67d1c043c7990cdc5bb25e39f604dd312d8f400590de887427ba50268/1600.jpg" alt="Bad card example"/>
>
> Sources: [Card Otaku](https://cardotaku.com/es/products/pokemon-card-game-clf-025-032?_pos=3&_sid=29fe0c4b6&_ss=r), [Price Charting](https://www.pricecharting.com/game/pokemon-japanese-vstar-universe/darkness-energy-257)

#### Special attacks and boss cards

Each boss has a special attack with different effects.
When the player defeats a boss, this one will become a card that will apply this attack.

> ![Example of a special card with an ilustration of an animal and icons indicating the effects](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/cartas.png)
>
> Source: [RauloSpaasp on Reddit](https://www.reddit.com/r/inscryption/comments/tb23hq/the_silent_lynx_part_17/)

#### Board reset

Once the player has made at leat three pairs, the board will be able to be reset.

> <img height="480" src="https://images.wikidexcdn.net/mwuploads/wikidex/thumb/b/bc/latest/20190730221013/Sello_Reinicio_%28Mentes_Unidas_206_TCG%29.png/640px-Sello_Reinicio_%28Mentes_Unidas_206_TCG%29.png" alt="Ejemplo carta buena"/>
>
> Source: [Wikidex](<https://www.wikidex.net/wiki/Sello_Reinicio_(TCG)>)

## Art

### Theme

The palette centers red as the main accent color, and a non-radical black and white, using beige for the cards.

<!-- Exported from Coolors.co - https://coolors.co/090909-ae2422-f2e2c7-ffffff -->

<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" viewBox="0 0 500 250" xml:space="preserve"><rect fill="#090909" x="0" y="0" width="125" height="220"/>,<rect fill="#ae2422" x="125" y="0" width="125" height="220"/>,<rect fill="#f2e2c7" x="250" y="0" width="125" height="220"/>,<rect fill="#ffffff" x="375" y="0" width="125" height="220"/><text x="10" y="235" font-family="Arial" font-size="6" alignment-baseline="middle" fill="#ae2422">Exported from Coolors.co</text><text x="490" y="235" font-family="Arial" font-size="6" alignment-baseline="middle" text-anchor="end" fill="#ae2422"> https://coolors.co/090909-ae2422-f2e2c7-ffffff</text>
</svg>

The idea is to pick up a dark fantasy style.

> ![Black and red contrast illustration](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/page.jpeg)
>
> Source: [Stand Still Stand Silent Comic by Minna Sundberg](https://www.sssscomic.com/comic2.php?page=258)

### Interface

Half screen will be used for visual cues and narrative, while the other half will have the board. The idea is to pick a really natural style, not overcharging the game with unnecessary elements.

![UI Draft](https://github.com/IES-Rafael-Alberti/GameOff2024TurboButaTeam/wiki/images/garabato.png)

## Audio

### Music

Music will be not that common, since this will create a bigger tension to the player. It has to be tense, not specially upbeat, even being slightly ominous.

Meanwhile, forest ambient sound will be used to further create immersion.

### SFX

To immerse the player even more, SFX are key, but these must fit on the context (forest), and the ones not on it must be subtle and/or few.
However, it’s important to include these sounds as feedback for the player of their progress.

## Game Experience

### UI

The user interface will be divided into two parts, one for the board and the battlelog, and the other for the enemy, the narrative and the health bars. The idea is for the player to see the boss while fighting.

### Controles

### Mouse

Clicks

### Controller

Joystick + X to select.
