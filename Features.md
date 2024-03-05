## Developers
<details>
<summary> Ads system by Joao Jubitana</summary>


This feature will handle all in game ads using the "Unity Legacy Advertisement" package.
- [How does it work?](#HowDoesItWork)
- [Additional Documents](#AdditionalDocuments)


<a name = "HowDoesItWork"></a>
## How does it work?
The feature consists of 3 scripts: 
<br>
### Ad Manager <br>
![Ad manager component](https://cdn.discordapp.com/attachments/1077558738430459984/1211969165578080347/image.png?ex=65f0213e&is=65ddac3e&hm=34f2db5ac133ffcbd73752da00367f328a65b0f9d9d95596975d4769a1770b99&)
<br>
Ad manager will be the main script to use for this feature. It can be used to call functions that will either play a skippable or unskippable ad on command. 
### Rewarded Ad Handler <br>
![RewaredAdHandler](https://cdn.discordapp.com/attachments/1077558738430459984/1211968490878013471/image.png?ex=65f0209d&is=65ddab9d&hm=4fec795a111d3444d3eb34c446fdcc12fee77e5922cecded986337c213b27e68&)
<br>
The rewared ad handler is will handle all the calls necessary for a unskippable ad to play and reward the player.
### Interstitial Ad Handler <br>
![InterstitialAdHandler](https://cdn.discordapp.com/attachments/1077558738430459984/1211968759959650334/image.png?ex=65f020dd&is=65ddabdd&hm=81759db16d5742435bc1d3d38a1b407cacf5686d9f57b99911a41d06ffc4dce1&)
<br>
This Interstitial Ad Handler will handles all the calls necessary for a skippable ad to play. These can be used for random ads like after a game or to stall in order for the game to load.
<br>
<a name = "AdditionalDocuments"></a>
## Additional Documents
### UML
![UML Diagram](https://cdn.discordapp.com/attachments/1077558738430459984/1211979233035943977/UML_Ad_system_2.png?ex=65f02a9e&is=65ddb59e&hm=4a677d20e2d1182626d5e6cef43c8614448b7225f86831fad08b8003132358d8&)
<br>
Here you can see what the idea is behind the scripts. The handler scripts contain all the functionality of the ads and the manager script will act as main point to call a ad of the chosen type.
### Video
[![Test footage](https://github.com/DanielNijkamp/FlippinWorlds/assets/70643013/2272b50a-824c-4f87-a3e7-d1a2a8d4b568)](https://youtube.com/shorts/TcPQF37cfn4?feature=share)

</details>

<details>
<summary>Random generation by Daniel Nijkamp</summary>

</details>

<details>

<summary>Ball Physics by Jordan Ross</summary>
This feature will handle all in game ball physics.

- [How does it work?](#function)
- [Additional Documents](#Docu)

<a name = "function"></a>
## How does it work?
The feature consists of 1 script: 
<br>
### Bouncer script component<br>
![Ad manager component](https://cdn.discordapp.com/attachments/1206589667026141204/1212714209159422012/code_bouncers.png?ex=65f2d71e&is=65e0621e&hm=66c01e16841c93d88a60ce250f0287df34cab21248ad9cd8d35f13ff034282ba&)
<br>
To make the script work I added either mesh colliders or sphere colliders onto the objects. this way the ball has something to collide with.
### Bouncer script <br>
![RewaredAdHandler](https://cdn.discordapp.com/attachments/1055106111948214314/1212738203329499167/bouncer_script.png?ex=65f2ed77&is=65e07877&hm=7f0ff46d2375d0b71638abcd0dbe20cc8c99b6399cc1b9642ac877e1cad240eb&)
<br>
this script will handle all the bouncy objects in the game, this way it feels more natural and realistic if the bounce is even across the board.
<a name = "Docu"></a>
## Additional Documents
### UML
![UML Diagram](https://cdn.discordapp.com/attachments/1077558738430459984/1211979233035943977/UML_Ad_system_2.png?ex=65f02a9e&is=65ddb59e&hm=4a677d20e2d1182626d5e6cef43c8614448b7225f86831fad08b8003132358d8&)
<br>
Here you can see what the idea is behind the scripts. The handler scripts contain all the functionality of the ads and the manager script will act as main point to call a ad of the chosen type.
### Video
[![Test footage]![Test footage](https://cdn.discordapp.com/attachments/1055106111948214314/1212755129749733466/test_screenshot.png?ex=65f2fd3a&is=65e0883a&hm=8e1a31c438da8cc53aeb5bef626675a481367fdd8f6c700da354d10d6c655a9c&)](https://www.youtube.com/watch?v=M-nqeP_i4vg)
</details>

<details>
<summary>Score system by Joao</summary>
This feature manages the player score durring the session.<br>

- [How does it work?](#HowDoesItWorkScoreSystem)
- [Highscore system](#HighscoreScoreSystem)
- [UML](#UmlScoreSystem)
- [Test footage](#TestFootageScoreSystem)
<a name = "HowDoesItWorkScoreSystem"></a>
## How does it work?
This feature will handlemanage the score for the player durring the game and after the game. 
<br>
<a name = "HighscoreScoreSystem"></a>
## Highscore System
The highscore system script is the main class that is used to track and update the score of the player durring their play session and add credits acording to the player's score. it only requires a scriptable object van het Obstacle Value Script.

<p align="center">
  <img src="https://cdn.discordapp.com/attachments/1206589667026141204/1214488802223984660/image.png?ex=65f94bd6&is=65e6d6d6&hm=52485239c27c2f3d67708a053f74703c9bb1398df739d336ecd6f1d5668f42a0&" alt="Highscore System Component">
<a name = "ScoreSystem"></a>
## Score system
The scrore system is a part  of the highscore system script. The way the player score is calculated is by using a score multiplier which is a variable that can be changed durring gameplay. it starts at 1 but can increase when powerups are used.

<a name = "UmlScoreSystem"></a>
### UML
<p align="center">
<img src="https://cdn.discordapp.com/attachments/1206589667026141204/1214494668004266004/image.png?ex=65f9514d&is=65e6dc4d&hm=8dcfac2be7aafc4d0b04742c76b4ceb6d61a2f8558e9458029d5b448daf8065c&" alt="UML">
</p>
<br>
Here you can see what the idea is behind the scripts. there is a interface that you can see as a base for the Highscore script. we also have the scriptable object of ObstacleValues and all the values of the objects in the machine. and obstacle types which will be used later on to identify the objects the player interacted with in order to give the propper amount of points.

<a name = "TestFootageScoreSystem"></a>
### Test Footage
<p align="center">
  <a href="https://youtube.com/shorts/9yzuskHzrl4">
    <img src="https://cdn.discordapp.com/attachments/1206589667026141204/1214499516644859944/image.png?ex=65f955d1&is=65e6e0d1&hm=c99f321e03800bfbce327a5e10af3e453c625f97f5c6f5d42e76d100befc4256&" alt="Test footage">
  </a>
</p>

</details>
# Artists