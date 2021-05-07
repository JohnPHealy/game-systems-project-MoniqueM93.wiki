# Episcape - Game Systems Project

## Early Development
The aim for this project is to create an platform obstacle course, with the objective to defeat enemies. The player will collect ammo along the way to aid their fight with the enemies. The more the player explores, the more ammo they will find, that will reduce the chances of losing out the the enemy. 

The idea of having hidden keys to being considered in the game, so further encourage the player to explore the map. These keys will be needed to unlock doors and move forward in the game. The below image shows, a rough idea of enemies, obstacles in the map and also ammo collection.

![](https://github.com/JohnPHealy/game-systems-project-MoniqueM93/blob/main/game3_sketch.jpg?raw=true)

## Final Game
Episcape is a 2D platformer game that is set in the days leading up to a virus epidemic. The game has a simple objective of leaving the building without getting sick. To do this, the player must collect the masks and hand sanitisers set out throughout the office map. The player must navigate through the map and leave the building without getting sick. There are health kits that can be collected throughout the map which will boost the players' health. However contact the virus or unmasked colleagues can lead to the players' health going down, and if it reaches 0 the game will end.

### Design
The game is designed with very simple pixel art, detailed to illustrate the office environment. The iPad app Pixaki was used to illustrate all assets of the game. The characters and props were created on Sprite sheets before being added to Unity. Props and decorations such as the desk, chairs, bookshelf, printer and water cooler were all added to the level using tilemaps. This helped keep the Unity scenes organized, as the non-interactable objects were placed in the backgrounds and didn't need much adjusting throughout the process of making the game. Sounds for the game were got from online open-source libraries. This includes the main menu music, the background music of the game and also the sound effects heard through interaction.

### Coding Mechanics
A lot of coding went into the game to pull off its mechanics of mask throwing and sanitiser spraying. There are particles of the virus floating through the map that the player can eliminate by sanitizing, also on a set time each coworker will sneeze and release more of the virus into the world. However, the player can stop the spread of the virus by putting a mask on their colleagues. Both of these are important in the game's completion as making contact with the virus can reduce your health by 5 while making contact with sick colleagues can reduce your health by 10. This makes the impossible for the player to complete the game without using masks or sanitiser, however, it gives the player is choice of how much sanitiser in masks they will use and if they want to take a chance with passing sick enemies. It also gives the player the element of responsibility when collecting the masks and hand sanitisers. At the start of the first level, there are secret hauls, so if the player takes the time to go to the end of the map they will find a large collection of masks, hand sanitisers and health kits, which could potentially boost their health up to the Max number.

### User Tests
Playtests were conducted on the game and feedback was taken into heavy consideration when creating the final game. In face to face playtesting one reviewer stated that the very start of the first level was very overwhelming, you had to act fast before even understanding what you had to do. As a result of this, the number of virus particles seen at the very beginning of the first level was taken away and all the player had to face was the sick colleague. Some tester also noted that it was difficult to avoid the virus, this was another reason way the virus at the beginning of the game was removed, so the player had a change to get use to the controls without major health decrease. Another user stated that the found it difficult to navigate the map because they were unsure about when they were taking damage. For this reason, is was added in for the user to have sigh in frustration when they take damage. Very quickly, the sound became overwhelming, so the coding was changed for the player to only sign when contact is made with the virus as the virus would be the most likely source of damage. Overall sound was also lowers following feedback from users stating that the music and sound effects were too loud.

**Game is Available at: [https://gamesbymon.itch.io/episcape](https://gamesbymon.itch.io/episcape)**

### Audio Sources
Sneezing A1 Sound Effect. Fesliyan Studios. Available at [https://www.fesliyanstudios.com/royalty-free-sound-effects-download/people-sneezing-191](https://www.fesliyanstudios.com/royalty-free-sound-effects-download/people-sneezing-191)

The Lounge. Benjamin Tissot - BenSounds. Available at [https://www.bensound.com/royalty-free-music/track/the-lounge](https://www.bensound.com/royalty-free-music/track/the-lounge)

Perception. Benjamin Tissot - BenSounds. Available at [https://www.bensound.com/royalty-free-music/track/perception](https://www.bensound.com/royalty-free-music/track/perception)

Spray Bottle Squirt 2. Epidemic Sound. Available at [https://www.epidemicsound.com/track/0BvjRO2AeS/](https://www.epidemicsound.com/track/0BvjRO2AeS/)

Throwing Sound Effect. SFXBuzz - Free Sound Effects. Available at [https://www.sfxbuzz.com/download/9-cartoon-sound-effects/140-throwing-sound-effect](https://www.sfxbuzz.com/download/9-cartoon-sound-effects/140-throwing-sound-effect)

Game Fail Sound Effect 2. Free Sounds Library. Available at [https://www.sfxbuzz.com/download/9-cartoon-sound-effects/140-throwing-sound-effect](https://www.sfxbuzz.com/download/9-cartoon-sound-effects/140-throwing-sound-effect)

Game Sound, Bright Synth Bell Musical Chime, Complete, Success. ZapSplat. Available at [https://www.zapsplat.com/music/game-sound-bright-synth-bell-musical-chime-complete-success/](https://www.zapsplat.com/music/game-sound-bright-synth-bell-musical-chime-complete-success/)

Female Sigh, 30 Years Old 1. Zapsplat. Available at [https://www.zapsplat.com/music/female-sigh-30-years-old-1/](https://www.zapsplat.com/music/female-sigh-30-years-old-1/)








