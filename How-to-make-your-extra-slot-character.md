##**Introduction:**

**What are extra slot characters?**

There are character mods with custom movesets, sprites, HUD, and much more, that do not replace Sonic, Tails, or Knuckles.
This is made easier with the help of the framework, with built-in functions and features and a detailed document that can help you have all the necessary functions for your characters.

##Important:
* Make sure to download the framework here and in your mod list, the framework must be below the Extra Slot character.

* https://sonic3air.boards.net/thread/28/esu-framework

* You may want to reserve your character slot if you want to share your extra slot character with the world, so that your slot has not already been chosen and/or conflicts with another reserved slot.
* To add your characters' IDs to the registered list, you need to follow few simple steps:
* Register on github.com if you haven't already. 

* Go to https://randomizer.extra-character-slots.com/ and generate any ID.

* Go to https://github.com/Cloudydude/ECSv8-Character-ID-Randomizer and make a fork of this repository.


##**Recommended tools **
> 1. Sonic 3 Animation editor
> 1. https://files.gamebanana.com/tools/setup_3b4e2.exe
> 1. Any software for sprites (recommend Graphics gale or asesprite or gimp)
> 1. https://www.gimp.org/downloads/
> 1. [https://www.aseprite.org/#buy](https://www.aseprite.org/%23buy)
> 1. https://graphicsgale.com/us/
> 1. For coding use Visual studio or notepad++
> 1. https://code.visualstudio.com/
> 1. https://notepad-plus-plus.org/downloads/

For visual code make sure you click on this icon to enter the marketplace

![](https://media.discordapp.net/attachments/1104981939938668605/1109705252535554122/Screenshot_2023-05-14_124155.png?width=58&height=58)
 
Then type s3air and you will find the plugin needed for lemon scripting.

![](https://media.discordapp.net/attachments/1104981939938668605/1109705252241936524/Screenshot_2023-05-14_124838.png?width=408&height=303)
 
##**Part 1 : The basics.**
We will start with some basic things we need to do to set up or extra slot character.
First make a folder, you can call it anything, in this tutorial, we will call it ES example.
 
In this folder, we must make 3 more folders, and call them palettes, scripts and sprites.
 
Next, we must have a mod.json file. Have this file and use it in your folder:
https://cdn.discordapp.com/attachments/1104981939938668605/1107371230710988951/mod.json

Next we need to set up sprites for our characters and a spritesheet. If you already have a character in mind and all the sprites needed ready, you can skip this part.
Go to sonic3air_game\doc\modding\sprites in your zip file of sonic 3 air.
Then get the following files that will be used for this tutorial.
* hud_life_sprites.json
* hud_life_sprites.png
* hud_text_sprites.json
* monitors.bmp
* monitors.json
* result_nameplate.json
If your Es character is based on Sonic, get the following files:
* signpost_sonic.bmp
* bluesphere_sonic.bmp
* bluesphere_sonic.json
* character_sonic.bmp
* character_sonic.json
* character_sonic_dropdash.json
* character_sonic_peelout.bmp
* character_sonic_peelout.json
* character_sonic_snowboarding.bmp
* character_sonic_snowboarding.json
* character_supersonic.bmp
* character_supersonic.json
* continue_icon_sonic_wait.bmp
* character_sonic_ending.json
* character_sonic_ending.bmp
* continue_icon_sonic_wait.bmp
* continue_icon_sonic_wait.json
* endpose_sonic.bmp
* endpose_sonic.json
* endpose_supersonic.bmp
* endpose_supersonic.json
* character_sonic_continue.bmp
* character_sonic_continue.json
* character_sonic_ending.bmp
* endpose_supersonic.json
* endpose_supersonic.bmp

If your Es character is based on Tails, get the following files instead:
* character_tails.bmp
* character_tails.json
* character_tails_continue.bmp
* character_tails_continue.json
* character_tails_ending.bmp
* character_tails_ending.json
* character_tails_tails.bmp
* character_tails_tails.json
* character_tails_tails_ending.bmp
* character_tails_tails_ending.json
* continue_icon_tails_tails_wait.bmp
* continue_icon_tails_tails_wait.json
* continue_icon_tails_wait.bmp
* continue_icon_tails_wait.json
* signpost_tails.bmp
If your Es character is based on Knuckles, get the following files instead:
* continue_icon_knuckles_wait.json
* continue_icon_knuckles_wait.bmp
* character_knuckles_continue.json
* character_knuckles_continue.bmp
* character_knuckles.json
* character_knuckles.bmp
* bluesphere_knuckles.json
* bluesphere_knuckles.bmp
* tornado_knuckles.json
* tornado_knuckles.bmp
* signpost_knuckles.bmp
* endpose_knuckles.json
* endpose_knuckles.bmp
We will deal with the cutscene sprites for Knuckles soon.
Then put them all together in the sprites folder.
Now go to sonic3air_game\doc\modding\palettes.
Depending on which character you chose, get their character_palette_(character) and bluesphere_palette_(character) files. Then put them on the palletes folder.
After that, replace the (character) with your reserved slot name. Like the following:
![](https://media.discordapp.net/attachments/1104981939938668605/1109703201889976320/Screenshot_2023-05-20_224332.png?width=285&height=163)

##**2: Naming the files for the ES character to work.**
Next up, we need to set up the sprites to make our ES character sprites function properly.
Let’s start with character_(sonic,tails or knuckles).json. We will use the sonic.json file for this tutorial.
![](https://media.discordapp.net/attachments/1104981939938668605/1108990450808922132/Screenshot_2023-05-18_164305.png?width=594&height=598)

“That’s a lot of things, how do I change them all?” Its simple really, for visual code we use the search icon and we can find all cases of sonic and replace it with slot(number).

Like here

![](https://media.discordapp.net/attachments/1104981939938668605/1109703705399402656/Screenshot_2023-05-20_224544.png?width=628&height=598)

You can do this on notepad to, simply  CTRL+H and do the same there

![](https://media.discordapp.net/attachments/1104981939938668605/1108990494207381524/Screenshot_2023-05-18_164853.png?width=344&height=111)

Make sure to click on the highlighted icon to replace them all. After that, save the edit and change the name of character_(sonic,tails or knuckles).bmp with character_slot(number).bmp and the json file you did the edits with character_slot(number).json

We will do it for super sonic next, do the same, replace any case of sonic and replace it with slot(number).

 ![](https://media.discordapp.net/attachments/1104981939938668605/1108990536167211148/Screenshot_2023-05-18_165924.png?width=677&height=598)

It should be something like this, remember it must be your slot number and not 105 unless your ES character takes slot 105. 
After that, replace the character_supersonic.json filename with character_superslot(number).json and character_supersonic .bmp with character_superslot(number).bmp.

Now we got to character_sonic_snowboarding and replace any case of sonic with slot(number) and change the name of character_sonic_snowboarding.json with character_slot(number)_snowboarding.json and character_sonic_snowboarding.bmp with character_slot(number)_snowboarding.bmp
##Hud life sprites
Now we go to our hud_life_sprites.json file and the inside of the file should be like this.
 
![](https://media.discordapp.net/attachments/1104981939938668605/1108990592333119599/Screenshot_2023-05-18_172328.png?width=819&height=135)

For this one, all you need to do is replace the name of the character your using with their slotnumber.

![](https://media.discordapp.net/attachments/1104981939938668605/1108990642551521392/Screenshot_2023-05-18_172454.png?width=906&height=127)
 
Just like this.


##Hud text sprites
This next one is similarly easy. Now we go to hud_text_sprites.json and scroll down until you find this

![](https://media.discordapp.net/attachments/1104981939938668605/1108990700319674368/Screenshot_2023-05-18_174828.png?width=889&height=362)
 
Simply replace, blue, or orange, or red with slot(number).

 
In the same file, go here and simply replace either the text that says continue_icon_(sonic, or tails, or knuckles) with slot(number), in this image, I changed the text that said sonic with slot105.

![](https://discord.com/channels/894047188689227857/1104981939938668605)

The following ones needs you to go to your char.number file.


##* Peelout and dropdash sprites:
Now we must go to our char(number) file and search peelout, make sure you find this line of code

![](https://media.discordapp.net/attachments/1104981939938668605/1108990825305743430/Screenshot_2023-05-18_220754.png?width=1240&height=273)
 
Once you do simply add the number of your slot on it or simply call it slot(number) instead of character_slot(number)
Something like this:

![](https://media.discordapp.net/attachments/1104981939938668605/1108990781093593108/Screenshot_2023-05-18_213229.png?width=1026&height=297)
 
Do the same thing for the dropdash too, just add character_slot(number) in character_slot%d_dropdash_%d or do it like in the image above.

Now time to go to the json files. First we go to character_sonic_peelout.json and the we will replace the “sonic_peelout” with the name you chose to call your peelout string.
In my case I do it like this.

![](https://media.discordapp.net/attachments/1104981939938668605/1108990897787514911/Screenshot_2023-05-18_223621.png?width=1064&height=232)
 
We do the same thing with the dropdash, replace “sonic_dropdash ” with how you named your keystring.
 
![](https://discord.com/channels/894047188689227857/1104981939938668605)

Monitors:
There is an easy way we can add set this up for your ES character.
 
This is what the current function looks like.


Replace it with this instead

Have this in text

``	//@ Original function taken from sonic3air_dev/scripts/objects/basics/monitor.lemon```
	``function u64 ExtraChar.getIconSpriteKey_char(number)(u8 type)```
	``{```
	    ``if (type == 0x01)```
	        ``return "monitor_icon_slot(number)"```
	    ``else if (type == 0x02 && Renderer.hasCustomSprite("eggman-lrz-blue-12") && System.getGlobalVariableValueByName("EggmanBlue.disableMonitorReplacement") != 1)```
	        ```return "monitor_icon_eggman"```
	    ``else if (type == 0x04 && Template_Shoes)```
	        ```return "monitor_icon_Templateshoes"```
	    ``else```
	        ```return base.ExtraChar.getIconSpriteKey_char(number)(type)```
	
	    ``return 0x00```
	``}```

We now must go to our monitors.json file and replace “monitor_icon_sonic” or “monitor_icon_tails” or “monitor_icon_knuckles” with monitor_icon_slot(number)

    else if (type == 0x02 && Renderer.hasCustomSprite("eggman-lrz-blue-12") && System.getGlobalVariableValueByName("EggmanBlue.disableMonitorReplacement") != 1)
    return "monitor_icon_eggman"

This allows compability with Blue glasses eggman, but make sure the Robotnik monitor in your monitors.json is still called “monitor_icon_robotnik” and make sure to put blue glasses eggman in a higher priority than any ES mod you have in your mod list.
Now for the custom speedshoes option.
The mod.json provided to you in this tutorial comes pre-installed with the things needed to set up your custom speedshoes monitor. But if you want to add it manually consider the following





 
This is how a normal mod.json file looks like. And this is how we will add our settings. We add a , after the second bracket that contains the “metadata” and we type “Settings”:. After that place the brackets  { and}
 
Just like in this image.







In the brackets we do the same but with []
 
Next up, we add the following inside our second settings brackets.
 
Internal name, you can name it how you want but we will call it here "Unique Template speed shoes"
Display name is how the option will be named when you go see it in the options. So if I call my display name “Speed Shoes Icon” It will show up there.
 
Variable is the most important one. I recommend calling the variable Slot(number)_Speed_Shoes or in my case Template_Speed_Shoes.
Now go to the beginning of your char(number).lemon file and put 
global bool Slot(number)_Speed_Shoes or Template_Speed_Shoes if you are me.

 
Like this. Above ExtraChar.startup_char(number)()
