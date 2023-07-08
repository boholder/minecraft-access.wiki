# Tutorial for Windows: From Purchasing Game To Installing This Mod

This tutorial tries to guide you step by step on how to set the whole thing up.
This tutorial is for Windows system, currently there is no corresponding tutorial for Linux, and this mod hasn't ready for macOS yet.

If you want to chat with other mod users or developers, please join [our Discord server](https://discord.gg/yQjjsDqWQX).
If you know where this tutorial could be improved, please let us know in Discord as well.

> The paragraphs in the block quotes are additional verbosity.
> They do not provide help with the installation, but they can give you a little more insight into things that are relevant.
> If you don't want to read them, skip and move on, you won't miss anything important.

[//]: # (## Index)

[//]: # ()

[//]: # (1. [Purchase the Game and Download the Launcher]&#40;#purchase-the-game-and-download-the-launcher&#41;)

[//]: # (    1. [Purchase the Game]&#40;#purchase-the-game&#41;)

[//]: # (    2. [Download the Launcher]&#40;#download-the-launcher&#41;)

[//]: # (2. [Choose and Install the Mod Loader]&#40;#choose-and-install-the-mod-loader&#41;)

[//]: # (    1. [Install the Fabric]&#40;#install-the-fabric-loader&#41;)

[//]: # (    2. [Install the Forge]&#40;#install-the-forge-loader&#41;)

[//]: # (3. [Install Mods]&#40;#install-mods&#41;)

[//]: # (4. [Additional Installation for Windows]&#40;#additional-installation-for-windows&#41;)

[//]: # (5. [Start the Game]&#40;#start-the-game&#41;)

[//]: # (6. [Upgrade the Game and Mods]&#40;#upgrade-the-game-and-mods&#41;)

[//]: # (7. [Some Helpful Links]&#40;#some-helpful-links&#41;)

## Purchase the Game and Download the Launcher

### Purchase the Game

> To be honest, you can play the Minecraft without buying it, the game itself is easy to be got, given the long and proven community building.
> The money we spend, in my option, is mainly used to buy a verified account, then you can join multiplayer servers with the official authentication turned on.
> And yeah, most servers have this authentication turned on.
>
> It is theoretically possible to install mods for pirated Minecraft, but I don't know how to do it,
> and for your and your computer's safety we don't recommend playing pirated games, so lets not discuss this further.

There are two editions of Minecraft: Java Edition and Bedrock Edition.
This Mod is only available for the Java Edition of Minecraft.
Don't worry about buying the wrong one, the two editions are sold in a bundle.

> While we need not concern ourselves with the Bedrock Edition, I would like you to know the differences between the two editions:
>
> At one time the Minecraft only had one edition, the Java Edition. Since Microsoft acquired Mojang Studios, the studio has launched a new Bedrock Edition.
> The Java Edition is available for PC (Windows, Mac and Linux), while new Bedrock Edition is available for smartphones, game consoles, etc.
> Microsoft makes the Bedrock Edition playable on Windows as well.
>
> Please also note that the Bedrock Edition in the next purchase link only contains the version that runs on Windows,
> the Bedrock Edition on other platforms, such as on smartphones, need to be purchased separately in the mobile app store.
>
> Time to back to the purchase.

There are currently two purchasable versions of Minecraft, [the Deluxe Collection](https://www.minecraft.net/en-us/store/minecraft-deluxe-collection-pc) and [the bare game](https://www.minecraft.net/store/minecraft-java-bedrock-edition-pc).
I can't stop you from buying the Deluxe Collection, but I want to remind you that things that the Deluxe Collection has more than the bare game are just virtual currency and items only in the Bedrock Edition, that we can't use and don't care.
By the way, if you've got a redeem code of this game, [here is the redeem page](https://www.minecraft.net/en-us/redeem).

The links will jump to the page of the corresponding language, and there is a "CHECKOUT" button.
Click it then the website will be redirected, then it require you to sign in before the purchase with a... Microsoft account, well, makes sense.
Your purchase will be tied to a Microsoft account.
Keep going after you have logged in, I don't know how to describe the purchase page, it's just plain fill in the purchase information and click on confirm.

### Download the Launcher

> The launcher is something that inherited all the way from old version of Minecraft.
> Like the launchers for some old PC games, you can use the launcher to choose which version of Minecraft you want to run, or to modify the game launch configuration.
> There are many kinds of launchers, anyone can write their own launcher to provide customized Minecraft game experience.
> The launcher we will download is provided by Microsoft, let's call it the official launcher.

At the end of the purchase process there will be a "Download Game" button or so to download the launcher.
If you've missed it, [here is the download page](https://www.minecraft.net/download).
The launcher is a normal executable file, run it and wait for the download of game to finish.
If the installation is successful, you will now have a new application called "Minecraft Launcher".

I'm not sure if the next steps require starting the launcher once first to get it to initialize something.
So try starting it. The first time you launch it requires you to sign in with your Microsoft account.

## Choose and Install the Mod Platform

> The original Java Edition doesn't support modding, but the community makes this possible.
> Like any other game, the mod loader is responsible for loading the mod files into the game at launch.

In order to use this mod, you need to modify the game, or to be precise, install a copy of the modified game that is ready for use, the mod platform installer will download and install it for you.

There are currently two mod platforms: the old and mature Forge, the young and flexible Fabric.
The mod platform itself and mods of Fabric and Forge are not compatible with each other.
This mod supports both Forge and Fabric.

> There is a third even younger mod platform, the Quilt. Quilt is currently compatible with the Fabric version mods, for now.
> It is still under development, so this tutorial will not give corresponding installation guide.

I really don't know how to briefly describe them.
As time goes by, the difference between the two becomes smaller and smaller.

Forge is an old school platform, existed almost as long as Minecraft.
Years of development have also made it, for example, its support for new versions will be slower than Fabric, but once launched it is stable.

Fabric is a modern platform with a lightweight design, fast support for new versions.
It will constantly update even within the same game version, requiring more frequent mod file upgrades (downloads and replaces) for users.

Originally there are many famous heavy mods only on Forge, they can modify Minecraft into almost another game, developing such mods in Fabric will be more difficult.
But as time passing by, many heavy mods have provided Fabric version.
And, there are many new good mods only provide Fabric version (some good people will port them onto Forge).

Which would you choose, Forge or Fabric? Basically you can only choose one, then expect all the mods you want to use support that framework.
I recommend Fabric because I have observed that most of the users of this mod use Fabric.
However, if you want to play on a specific multiplayer server, ask the administrator in advance what platform they need the client to install.
By the way the vanilla servers do not require the client to install a specified platform.

In fact, you can keep two platforms at the same time with the official launcher.
But for bad historical design reasons, you need to replace the contents of the "mods" folder with the corresponding mod files before every platform switch (i.e. running a game based on a different platform), which is a pain.

> You can write Powershell or batch scripts to implement automatic file replacement, but this is a complex topic and will not be expanded here.

### Install the Fabric Loader

### Install the Forge Loader

## Install Mods

mod loader本身没有管理mod的功能。

## Additional Installation for Windows

## Start the Game

Microsoft's launcher is a bit complicated and I feel the need to describe how to launch the game.

## Upgrade the Game and Mods

## Some Helpful Links

* [The manual of this mod](https://github.com/khanshoaib3/minecraft-access#features) - Check what features this mod provides.
* [Minecraft Wiki](https://minecraft.fandom.com/wiki/Minecraft_Wiki) - Has details and guides on everything about Minecraft.
* [Minecraft Survival Guide (Season 2)](https://youtube.com/playlist?list=PLgENJ0iY3XBjpNDm056_NSPhIntVMG0P8) - A great series by Pixlriffs, highly recommend for beginners.
* [Playability Discord server](https://discord.gg/yQjjsDqWQX) - Again, you can join our Discord server if you need help in setting up the mod or any issue related to Minecraft Java.
* [Twitter](https://twitter.com/shoaib_mk0) - You can follow the developer on Twitter to get notification when a new update drops.
* [Patreon](https://www.patreon.com/shoaibkhan)

### Quality of Life Mods

* Presence Footsteps [Fabric](https://modrinth.com/mod/presence-footsteps),[Forge port](https://www.curseforge.com/minecraft/mc-mods/presence-footsteps-forge) - Footstep sound enhancement mod, highly recommend.