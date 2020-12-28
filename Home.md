This is the wiki for Clown Church, a Quake level created by Casey Jarmes. The pages here were written at different times during development and contain some outdated information, but could be interesting to read through if you were curious about my development process. I will try to condense all of that information the best I can on this page.

* **Inspiration**
* * The inspiration for this level came about when I learned TrenchBroom allows for colored lighting in Quake levels. Unsatisfied with the constant browns and greys of the base game, I decided to create a weird, garish, colorful level. I decided to make the level a circus, to better explain the colored lighting. I was unsure of how to do this properly, due to the textures available, until I played a Deathmatch level a friend created that took place in a church. Impressed with the texturing, I decided to combine the circus lighting with a temple aesthetic, creating the idea of a cult of clowns living in the sewers, similar to Stephen King's IT.
* * To test this idea, I created a mini-map, screenshotted below.
* ![](https://i.imgur.com/xZ65Rr6.png)
* **Preproduction**
* * First, I decided upon a small group of enemies and weapons to feature in the level. For enemies, I chose Ogres (reflavored as clowns with chainsaws and exploding pies), Fiends (reflavored as circus monkeys), Rotfish (reflavored as piranhas), and a Shambler (the level's boss, reflavored as a powerful clown priest). For weapons, I decided to use the nailgun, grenade launcher, and lightning gun.
* * Later in developement, I decided to replace the Fiends with Knights. Although I do enjoy the idea of fighting circus monkeys alongside clowns, the rivers and pits of the level do not work well with Fiends, which jump all over the map. I also replaced the lightning gun with a super nailgun, because of the water in the level.
* * Next, I worked out a basic level layout. The player begins in a dark, grimy sewer, where they have a shootout with an ogre. Continuing through the sewer, they come across a figure eight patrolled by a pair of ogres. Past there is a door that opens up, revealing the temple. The player fights a knight on a rope bridge then climbs a staircase up to the temple as a pair of ogres rain grenades down on them. After killing the two ogres, the player comes across a locked door. The player can then go right, going through a room full of crates where they can ambush an ogre, or go left, fighting an ogre on a ramp. Regardless, they will come across a key guarded by two knights. As they unlock the door and step through, a trapdoor opens, dropping them into the underground lake below the church, where the player fights of a swarm of rotfish. The player finds an elevator behind a waterfall that takes them back into the sewer. This time avoiding the trapdoor, the player walks into a chapel filled with knights. The player kills the knights and steps through a door hidden behind a stained glass window, which leads up to the roof. On the roof, the player fights a shambler in front of a bell tower.
* * This bubble diagram was created to show the level layout:
* ![](https://i.imgur.com/rGtn5ew.png)
* * Although I did not have to map out the entire level, I created topdown diagrams for the first two sections of the level, shown below:
* ![Sewer 1](https://i.imgur.com/u2BvHpS.png)
* ![Sewer 2](https://i.imgur.com/ZRDDeRQ.png)
* **Greybox**
* * Mapping out the level went fairly well, aside from a few hiccups. Initially, the ogres in the sewers would charge the player, fall into the rivers, and get stuck. This was fixed by making their paths larger and adding a lip around the paths.
* * The underground lake was the most complex part of the level to map out. To create it, I first made a box and sliced it into a grid. Grabbing intersection points, I pulled them around to create an uneven wall, with the lowest vertices going further inward to create a rounded lake bottom. I then created a floor stretching beyond the walls, created a layer of water with the same dimensions above it, and incased it all in a second box to avoid leaks. It was messy, but it got the job done and kept the level from just being a box.
* * This youtube video shows me testing out the greybox:
* * [![Greybox](http://img.youtube.com/vi/lASZ8WnhzoI/0.jpg)](http://www.youtube.com/watch?v=lASZ8WnhzoI)
* **Texturing/Lighting**
* * Clown Church uses a custom WAD created by mish-mashing textures from normal quake, BulowWad2 by Dave Bullow, kdmtex by 2kell, and apoc by 2kell. Each of these WADs was downloaded from https://www.quaddicted.com/files/wads/
* * Texturing the map went fairly smoothly; little in the map required complex texturing and I had a good grasp on how the map would look before creating it. Lighting was more difficult. Due to an odd bug, my lighting was corrupted, resulting in all lights either being red or a weird disco color. Although I did appreciate the disco lighting, I decided to fix it for more control over the map's appearance. With help from the QuakeMapping Discord, I figured out the error and fixed it
* ![Messed up lighting](https://i.imgur.com/b1vFBsB.png)
* * For this map, I wanted there to be strong contrast between the dark, dull sewers and the bright, colorful clown temple. I initially experimented with flashing lights and making the tunnels darker, but ultimately decided against these lighting effects, feeling that having a level with fair gameplay was more important than aesthetics.
* * This video was filmed after preliminary texturing was completed.
* [![Basic textures](http://img.youtube.com/vi/AWEhbnQwHio/0.jpg)](http://www.youtube.com/watch?v=YAWEhbnQwHio)
* **Playtesting**
* * I did two rounds of playtesting with acquaintances of mine, one after texturing and one after lighting. The results from those playtests can be found on these pages:
* * [Playtest 1](https://github.com/caseyjarmes/ClownChurch/wiki/December-10th-Playtesting)
* * [Playtest 2](https://github.com/caseyjarmes/ClownChurch/wiki/December-17th-Playtesting)
**  Watching the playtesters play the map, I realized a few errors with the map to improve on. The jump to get past the trap door was needlessly difficult, so I added a small path instead. Both playtesters got lost in the underground lake, so I added a path of ammo to steer them in the right direction. They also helped me realize that the door to the chapel should stay open after being triggered and that the elevator out of the lake needs to go back down after use.
* **Finalized Map**
* The map can be downloaded from the main Github page. Below are some screenshots from the finished map.
* ![](https://i.imgur.com/9OQbY3M.png)
* ![](https://i.imgur.com/mzyeMxj.png)
* ![](https://i.imgur.com/uju81WB.png)
* ![](https://i.imgur.com/Bepa4vX.png)
* * Finally, this video shows a complete commentated playthrough of the map:
* https://www.youtube.com/watch?v=a5f5sEcgsOA