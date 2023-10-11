# Warrior Ninja
Hi everyone. I'm Atakan and welcome to my 2D project.

I worked as a game developer, map designer and project manager in this game project but all the designs in this project are assets.


# Project Information
_In this section I will talk about the classes i wrote in this project._


***


# Classes

## [CharacterProperties.cs](https://github.com/mesut-atakan/Unity2D_NinjaKnight/blob/main/Assets/Scripts/Character/CharacterProperties.cs)

```
internal abstract class CharacterProperties : MonoBehaviour
```

In this class, the common properties of the main character and the enemy chracter are written and this class Inheritance the `Player Controller`, `EnemyAI` classes.

>`#rgb(90,90,90)` **common properties** `#rgb(90,90,90)`
>* character Move Speed
>* is dead
>* Character Move()
>* Take Damage()
>* Damage()


***

## # [PlayerController.cs](https://github.com/mesut-atakan/Unity2D_NinjaKnight/blob/main/Assets/Scripts/Character/PlayerController.cs)

In this class, functions and variables are written for the player to move the main character, run, jump and attack.
>![Horizontal](https://cdn1.byjus.com/wp-content/uploads/2021/07/horizontal-and-vertical-lines-2.png)
>> This character's left and right movements were enabled by using horizontal input data.