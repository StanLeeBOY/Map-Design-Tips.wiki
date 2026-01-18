# How to place spawnables

Often, I see that levels for Bonelab often make all spawnables look very computer generated and 'fake'.

To prevent this:
* **Disable Progrids snap** - This is this main factor (In spawnables) that makes everything look fake, turning off grid snap will NOT kill you, trust me.
* **Rotate randomly** - Throw around the rotation tool after placing a prop. Although, this mainly relies on what you're going for. Realistically, objects will have a relation so it looks like they have interacted at once. But a purely digital look will depend on perfectly placed almost surgical placement
* **Change the type of prop** - For example in a barrel stack just make a couple A or a few B (Possibly metal/wood barrels too), just go crazy with it.

# Enemy placement

This is a difficult one to improve, I'd make **a LOT of test maps** on this if you were to get really good at this. I do have a few notes though!

### Enemy Behaviours

In Bonelab all enemies behave differently depending on their placement in the level. This is done using the Spawn AI settings option with a manipulated nav mesh.

![image](https://github.com/user-attachments/assets/25be71c7-7b60-47d1-92de-1ba6c62cc706)

As you can see in my settings for a nullbody I have an Override Config called: "NullBody_5mVision_1". This is because the Nullbody is meant to see the player before they both can reach eachother, giving the Nullbody in this situation a fighting chance. My config files are in the path `Assets\SLZ\Data`

# Direction / Hints

In most games there are subtle hints on how to solve a puzzle or where to go. This can be done a dozen different ways. The most common is by using **Decals**, such as the infamous yellow paint.
<img width="557" height="497" alt="image" src="https://github.com/user-attachments/assets/6e601937-e02b-4e8b-a7b9-3a1aa87c9158" />


Although you don't _**need**_ decals. You could use your geometry to direct the player. This is what Blade and sorcery does. This method is done by making Hallways smaller in a direction the player doesn't want to go or making less indents/markings in a hallway that the player isn't meant to be in.
<img width="790" height="808" alt="image" src="https://github.com/user-attachments/assets/ba41d754-b3b0-4cbd-8dc1-46fb1307899d" />

It is also useful to know about **Light Marking**. Light marking is the method of placing torches or light beams in an end goal. This can also be done by pointing a light to or on an object that might be useful in giving direction.
<img width="521" height="750" alt="image" src="https://github.com/user-attachments/assets/8d924c01-d2a7-4538-87b6-fd80d25d7a98" />


# Linear and Non-Linear Level Design

## Linear
<img width="975" height="413" alt="image" src="https://github.com/user-attachments/assets/862e9556-7547-4911-b388-50815bb195e5" />

Linear level design is a rather simple art. It's composed of making a simple path and point for the player. This method of map design can be very easy to make and good in some circumstances. These circumstances differ from moment to moment. If you're introducing the player to climbing or a similar feature that's used often you have to add choke points where the player is forced to follow a linear path to learn this feature.

### Choke Points

Choke points are just isolated areas to learn a new feature. Giving a little bit of a break to the player and allowing you to make more complex levels later. Although this might feel like dumbing down your game/mod it really is a balancing act of allowing the player to figure out a new feature themselves and directly teaching the player. This is all a way of building Mystery.

## Non-Linear
<img width="864" height="929" alt="image" src="https://github.com/user-attachments/assets/1dc629e1-8185-447c-ac00-7b1b52f8373d" />


Linear and Non-Linear level design go together like bread and butter, in some areas like learning opportunities it's better to use linear level design, whereas in genuinely fun gameplay you need to go all in with Non-Linear Level design.

Non linear level design is making a level with multiple choices and different paths, letting the player discover how to use their newly found skills or items. This is what makes game speedrunning fruitful and fun, if everything was linear there wouldn't be any new path or time skip.

To pull off Non-linear level design you can do research and development of what will be good with your project. The way I did this is by having what I like to call "Game Design Gardens" These are scene that you play around in to perfect one specific feature. Make sure it is limited to 1 to 3 simple features or 1 complex feature.

### Example of one of my Game Design Gardens on Void-Logic

![Doors](https://github.com/user-attachments/assets/23e1ede2-16eb-4ea7-b94c-247093bb9c31)

![Launchers](https://github.com/user-attachments/assets/95d2a725-5146-43b1-8151-afb9600b49d7)

![LargeLauncher](https://github.com/user-attachments/assets/0cb3767c-e7a2-49bf-854c-3cfd7d4688ea)

This scene is one of the more simple examples of a Game Design Garden. This was made when I was grasping Void-Logic for the first time ever. If I were to recreate this I'd maybe make a level more resembling of an actual campaign level, not a simple test map. I'd do this by adding actual gameplay elements used in my levels. Such as: Slow-Mo Triggers, Enemy Spawns and Avatar Changing.