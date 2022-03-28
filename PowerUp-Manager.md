# Boost & Power-Up Manager
## Introduction
### About me
I'My name is Andreu Landa and I'm studying a degree in videogames in the CITM. This repository has been created as a part of an assignment of second year's subject Project 2.

### What are Power-Ups
Power-Ups are objects or items that can benefit the player or hinder gameplay, not all Power-Ups have to be good. In conclusion, they are a type of mechanics that appears in various games.
### First Power-Ups
The first known game to use this type of mechanics is the famous Pac-Man, where each map had 4 "Power Pellets" that gave the player the opportunity to eat ghosts temporarily.

![Pac-Man](https://c.tenor.com/_tQ2wsNIclAAAAAC/pacman-video-game.gif)

Another great game that featured a variety of Power-Ups was Super Mario Bros. Who introduced 3 different Power-Ups that increased the potential of this game with very innovative mechanics.

Those Power-Ups are:
* Super Mushroom

![Mushroom](https://thumbs.gfycat.com/HotGleamingCorydorascatfish-size_restricted.gif)

* Starman

![Starman](https://static.wikia.nocookie.net/mariokart/images/f/f5/StarMK8.png/revision/latest/scale-to-width-down/250?cb=20140520034126)

* Fire Flower

![FireFlower](https://j.gifs.com/r0V2wE.gif)

## Arcade power-Ups
Where power-ups were most affected was the mythical arcade games, where interacting with power-ups was one of the main mechanics. Some of the most popular games are:
* Arkanoid: In this breakout game you have to break all the colored bricks with one ball, the player controls a bar to bounce the ball and aim it, when the ball destroys the bricks there is a possibility that they drop a random power-up that will give the player advantages such as firing rockets or lasers, increasing the size of the bar…

![Arkanoid](https://arrcwoodstudios.com/wp-content/uploads/2021/02/arkanoid-gameplay.gif)

Arkanoid Power-Ups description:

![Arkanoid Power-Up](https://1.bp.blogspot.com/-C6BPGpygsPk/XppRMNIHE2I/AAAAAAAADDI/Famsl92n3ukdnOyiBFo6nqz9a6-CVN6NACLcBGAsYHQ/s1600/Arka8.jpg)

* Bomberman: In this franchise, different players face each other by placing bombs in order to be the last to stand. When bombs destroy the blocks on the map, they can drop different power-ups that give the player that destroys more blocks the ability to take advantage of other players.

![bomberman](https://www.hyperhype.es/wp-content/uploads/2020/12/gif1.gif)

* Donkey Kong: In this platform game of the Mario saga, the player must reach the top to rescue the princess, but to make it he must dodge the barrels thrown by Donkey Kong, for this, at different points on the map, there are some hammers that Mario can use to destroy barrels temporarily without having to dodge them.

![DonkeyKong](http://31.media.tumblr.com/ecac7b2680e5d0abf29635fa80a34f93/tumblr_msh49o2irp1sp4ahlo1_400.gif)

## Power-Ups in RPG
Power-ups are very important in role-playing games, as in the majority of these genres, the characters have different attributes, and players need to increase those attributes in order to make their character stronger.
# Atributs/Stats & boosts
There are many different ways to represent and modify attributes
* Dark Souls: In dark souls you can choose different classes that prioritize different attributes and allow the player to improve them depending on the style of play he wants. When you kill enemies you gain souls that can be used to increase stats.

![DarkSouls Class](https://cdn.hobbyconsolas.com/sites/navi.axelspringer.es/public/styles/1200/public/media/image/2016/03/579218-dark-souls-3-mejores-clases-personajes.png?itok=8FaKg-f_)

![](https://images.saymedia-content.com/.image/t_share/MTg3MDkxOTk3NzEyOTgzNTM1/guide-to-character-stats-in-dark-souls-iii.png)

* Shakes & Fidgets: As with Dark Souls, Shakes & Fidgets also has different classes that modify the player's attributes. Wizards improve attack by improving intelligence, warriors improve strength, and archers by dexterity.
These attributes can also be improved with the coins you get in the game, or with the equipment that is obtained by performing the various missions or in the store.

![](https://en.number13.de/content/images/size/w300/2020/05/berserker_image.jpg)

![](https://cdn.akamai.steamstatic.com/steam/apps/438040/ss_1b37a0155b3492c92efd46c86d0343eccf300114.1920x1080.jpg?t=1647278358)

* Pokemon: In Pokémon each pokémon has stats that will depend on its type and role. Attributes scale with each pokemon level and consumables.
During a fight, there are certain attacks and objects that can modify the stats of both the player's pokemon and the opponent's, these buffs/debuffs remain throughout the fight as long as the affected pokemon is not changed.

![](https://www.serebii.net/platinum/shaymin-sky.png)

![](https://www.serebii.net/attackdex/growl.png)

* Vampire Survivor: In this game, all the characters have the same basic attributes, but depending on the character you choose, you will get a different buff and start with a specific item.
You can also evolve objects if you combine them properly. In this game player can unlock permanent advantage using gold in the PowerUp selection menu

![](https://theclashify.com/wp-content/uploads/2022/02/VS-Guide-8.jpg)

![](https://oyster.ignimgs.com/mediawiki/apis.ign.com/vampire-survivors/a/ab/Vampire_Survivors_powerup.png)

* The Binding of Isaac: This game has a lot of power-ups, consumables, trinkets… And the player has to know how to combine them to take advantage, because some objects will make the run hardest and others will change Isaac stats drastically and the chance to transform it and make the run easier.

![](https://moddingofisaac.com/modfiles/5db889f56015/screenshots/2.jpg?v=c70411)

![](https://waytoomany.games/wp-content/uploads/2018/04/binding-of-isaac-items.png)

## Conclusion
Power-ups have existed in the world of video games since its beginning and have been a fundamental part of many successful video games, they were among the first alternative mechanics introduced in games and even today they continue to be a very important part in many of them and more complex.

## Code Implementation
First of all we need to set the attributes for the characters, so we need to create our classes and add them to the module.
This class will need a constructor, destructor, the boolean awake(), a float method for every attribute and also another float for each attribute.

![](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-NWzqlx_EJartkoxcL8A3VnOnSyp0bM042FjfU1pcrcTr2iEeK4OQkTf7AFLvshfVRLTQFNR4P5KvhKrcim7ocYoD12AQwB6hvzJHs=s512)

In the .cpp initialize attribute class and in the awake set attributes’ values.

One time attributes’ values have been set, call methods to return the value of each attribute.

![](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-OrCaQQbYudZ2lbYPaEY185Wh2wUjrYWeXGd1QK5VyWho5LbVRUhOvype_yjAKsh3PT9F6KVb8JqYe-BPi-NfSP0UKeZgLi8LXZFuA=s512)

Now that attributes have been set it’s time to create a boost manager to modify the value of character stats depending on the power-ups.

Create a struct with the different Stats and inherit the class from the module, we will need booleans Awake and Update and as void as we need, depending on our game’s power-ups, in this case, we only will increase the value of the stat we want using a float.

![manager.h](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-O9UW68dMWDvsaip6PrO8iVyUbG0C0j70GPoPxS0lOV2XRoWAyNfWB7HwrO4jIX5z2fdaNqJIOwtgvEJIgRa15JvmiThQmmjNMSmCs=s512)

Initialize the .cpp adding the constructor and destructor and the awake bool.

In this method we need to pass the stat we want to modify and the value, depending on the stat we use a switch to change only its value like you can see in the next picture.

![](https://lh3.googleusercontent.com/keep-bbsk/AGk0z-PKFJMqZi6cA3Ld4m4MNI6-zrte6ffLVqsvXWufznTucTEFjBN2GHNwe-bLAhIhzER18Fjy1CqCUUl_VRqkiBHCxXpdf7yqLFYgcUI=s512)

Now we have implemented the manager and for call it we just need to set a condition in the Update() and call the method.

