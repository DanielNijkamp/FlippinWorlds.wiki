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





# Artists