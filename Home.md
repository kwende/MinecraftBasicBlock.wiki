The following are my notes and instructions on building a Minecraft mod for current programmers. General programming concepts are left out and an emphasis is made on the architecture and workflow of Minecraft mods as opposed to step-by-step guides that skimp on understanding of _why_ you're doing something and instead walk you through _what_ to do (I often wonder if a lot of modders really understand the why). The assumption here is that you're seasoned and don't need to be handheld through the basics of software development: you can figure out how to setup your dev environment, what color schemes you prefer, etc. (I swear, if I sit through another tutorial where the author spends any time telling you how to set up your dev environment's color scheme like they prefer I'll puke). 

**However**, it is assumed that you know absolutely nothing about modding in Minecraft and that you're likely 1) a programmer who is 2) here because you want to make something for your kids. I'll talk to you like I would like to be talked to. Hell, I'm actually writing this tutorial as a means of educating myself on the subject, so this is kind of an exploration together. 

**The basics**

First, this tutorial is focused on Minecraft Forge; in particular, Minecraft Forge 1.16.x. My guess is I'll take the track most taken by other authors of tutorials and fade out, leaving you to toil on your own in later versions (hopefully not the case), but nonetheless -- that's what this tutorial is angled towards. 

Second, what is this "Forge" thing? If you want to know the gritty details, head over to [Wikipedia](https://en.wikipedia.org/wiki/Minecraft_modding), however the general concept is that there's two versions of Minecraft: the Bedrock and Java editions. The Bedrock Edition is written in C++ and has an official API; whereas Mods for the JAVA edition require reverse engineering and, essentially, the development of "loaders" (such as Forge) which enable a stable API for developers to tweak Minecraft. When you bootstrap Minecraft, you do so through a class of applications called a loader (of which Forge is a member), and in the case of Forge it gives you the ability to program against it. The Java edition tends to be angled towards desktop machines; the Bedrock edition consoles. It seems rather confusing and stupid, if you ask me. 

**First step**

Given the somewhat hacker community-esque nature of Forge, you'll be often confused about what to actually do to make a mod. Fortunately, the Forge community has built a basic "boilerplate" code base that we can download and modify to bootstrap our efforts. Head over to [http://files.minecraftforge.net/](http://files.minecraftforge.net/) and download the latest (or preferred) MDK (Minecraft Developer Kit). WARNING: the site this thing takes you to in order to download the files is a spam-filled cluster of advertisements; to properly download what you want, wait a minute for the timer in the top-right corner to count to zero and then click "Skip". 

Your file will download. UnZip. There are things to replace and modify if you want to publish your mod (names of the mod, for example) in various configuration/source files, however, we're going to focus on the structure of things for now and worry about these more extraneous details later. 

**Second step**

Open up `src/main/java/com/example/examplemod/ExampleMod.java`. This can be thought of as the entrypoint to your mod, and is the class that is loaded, analyzed and executed by the Minecraft Forge loader. Thinking of it as `int main()` is a good idea.  

