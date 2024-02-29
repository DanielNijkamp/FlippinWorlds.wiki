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

When considering implementing procedural generation we decided to create systems to randomly generate objects inside the pinball machine instead of generating the entire playing field

## Generators

We have for the moment 2 types of generators, both are isolated objects with zero dependancies on others. gizmos may be available depending on what kind of configuration is enabled and will show things like where the objects might be spawned and their orientation.

### Linear generator

Is able to generate in a straight line, the values you can tweak is:

* Number of obstacles
* Spacing (offset between each obstacle)
* Line rotation Angle (Rotation of the line itself)
* Obstacle rotation (Rotation of individual objects)

![LinearGizmos](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/6b3909aa-6a68-42e2-807b-87b6bac38570)
![GeneratedLinear](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/2d8c3b13-f9bf-4bd0-b960-ebf32b62a97d)

### Radial generator

Is able to generate a objects in a circular radius, the values you can tweak are:

* Number of obstacles
* Offset (offset from the center)
* Enable rotation
* Rotation speed (how fast it rotates around the center)

![GizmosRadial](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/2180985b-18dd-452a-aa97-28e9a7ee0578)
![GeneratedRadial](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/b6239e4b-e33d-42e4-bbc3-5af877702305)



## Randomization

It was decided make the generators have their own randomization, meaning each generator can have specialized settings on how random it should generate since. eahc generator has options like: Number of obstacles, Offset and some other settings specific to each generator. these can be fixed amounts or be randomly generated values from a Min-Max range. 

## UML 

Here you can see a UML of how the generators and the scripts for having random values.
![Blank diagram](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/5798f486-8e91-43bd-a581-11a8b11d8502)


## Test footage

![ProefExamen-Procedural-Generation-Android-Unity2022 3 19f1_DX11_2024-02-2913-39-04-ezgif com-crop](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/a104222d-118b-4298-9721-35ddcee14201)
![ProefExamen-Procedural-Generation-Android-Unity2022 3 19f1_DX11_2024-02-2913-34-59-ezgif com-crop](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/ce0a8910-4b2f-41ac-8d5a-e8a2ec2eaf3c)
![ProefExamen-Procedural-Generation-Android-Unity2022 3 19f1_DX11_2024-02-2913-23-02-ezgif com-crop](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/d029f9c5-5304-46bd-aa43-6c5787218917)
![ProefExamen-Procedural-Generation-Android-Unity2022 3 19f1_DX11_2024-02-2913-21-48-ezgif com-crop (1)](https://github.com/DanielNijkamp/FlippinWorlds/assets/70896820/cafebee6-2450-4cdb-ad7b-f441be14798e)

</details>


# Artists