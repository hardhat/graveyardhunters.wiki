# Graveyard Hunters

A turn based asymmetric strategy game on a square isometric grid with 3/4 view, with the player as hunter going against waves of enemies.

![image](https://user-images.githubusercontent.com/493848/168395312-83331ab5-d26c-497e-8a9c-cd0391ea69c4.png)

### Enemy Types

* Bat - attacks: drink blood (bat gains HP)
* Rat - attacks: bite (lose HP)
* Thrall (female half vampire under control of Dracula) - attacks: claw (lose HP), drain life (curse type, transfer HP)
* Dracula - attacks: drink blood (drac gains HP), drain life (curse type, transfer HP)

### Player

* Attacks: throwing dagger (HP damage to target), holy water (freeze), stake (kill un-dead)
* Health potion for +HP
* Uncurse salve to cure drain life

![image](https://user-images.githubusercontent.com/493848/168333504-07b9f9b1-b3ac-41f3-8110-5b1b81e62688.png)

64x96 (double the sample below: 32x48) pixel {standing, walking x 8, sitting} in 4 directions, dead x2
https://opengameart.org/content/isometric-people

### Environment

![image](https://user-images.githubusercontent.com/493848/168395341-d19d9d4c-3973-40e9-9d9f-6200e2903891.png)

Using tiles from: https://opengameart.org/content/isometric-64x64-outside-tileset

* Graveyard grass (passable)
* Graveyard mound of dirt (passable)
* Head stone of various styles (impassable)
* Fountain (refill holy water)
* Stick (refill stake)
* Skyline
* Grid (3/4 view isometric)

### HUD

* Player health
* Player inventory: dagger, holy water, stake, health potion, uncurse salve
* Dracula health meter (boss fight)