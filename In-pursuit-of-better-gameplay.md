# How to place spawnables

Often, I see that levels for Bonelab often make all spawnables look very computer generated and 'fake'.

To prevent this:
* **Disable Progrids snap** - This is this main factor that makes everything look fake, turning off grid snap will NOT kill you, trust me.
* **Rotate randomly - Throw** around the rotation tool after placing a prop.
* **Change the type of prop** - For example in a barrel stack just make a couple A or a few B, just go crazy with it.

# Enemy placement

This is a difficult one to improve, I'd make **a LOT of test maps** on this if you were to get really good at this. I do have a few notes though!

### Enemy Behaviours

In Bonelab all enemies behave differently depending on their placement in the level. This is done using the Spawn AI settings option with a manipulated nav mesh.

![image](https://github.com/user-attachments/assets/25be71c7-7b60-47d1-92de-1ba6c62cc706)

As you can see in my settings for a nullbody I have an Override Config called: "NullBody_5mVision_1". This is because the Nullbody is meant to see the player before they both can reach eachother, giving the Nullbody in this situation a fighting chance. My config files are in the path `Assets\SLZ\Data`

# Direction / Hints

In most games there are subtle hints on how to solve a puzzle or where to go. This can be done a dozen different ways. The most common is by using **Decals**, such as the infamous yellow paint. Although you don't _**need**_ decals. You could use your geometry to direct the player. This is what Blade and sorcery does. This method is done by making Hallways smaller in a direction the player doesn't want to go or making less indents/markings in a hallway that the player isn't meant to be in. It is also useful to know about **Light Marking**. Light marking is the method of placing torches or light beams in an end goal. This can also be done by pointing a light to or on an object that might be useful in giving direction.

## Example of Light Marking

![image](https://github.com/user-attachments/assets/1c6bc6bd-48df-4b31-9fd7-423999873838)

# Linear and Non-Linear Level Design

## Linear

Linear level design is a rather simple art. It's composed of making a simple path and point for the player. This method of map design can be very easy to make and good in some circumstances. These circumstances differ from moment to moment. If you're introducing the player to climbing or a similar feature that's used often you have to add choke points where the player is forced to follow a linear path to learn this feature.

### Choke Points

Choke points are just isolated areas to learn a new feature. Giving a little bit of a break to the player and allowing you to make more complex levels later. Although this might feel like dumbing down your game/mod it really is a balancing act of allowing the player to figure out a new feature themselves and directly teaching the player. This is all a way of building Mystery.

## Non-Linear




