# Welcome to the Shadowlight Engine wiki!
![Shadowlight Studios](https://cdn.discordapp.com/attachments/368414456088231936/368415664639311873/Background.png)
# Overview
## History
The Shadowlight Engine was created so that Shadowlight Studios could do the stuff they wanted to do in their game, The Way Back.

No Way Back was a 2D, top-down, RPG Maker horror game made for a game development class in 2016. Because of it's success, Marcus decided to get some friends together and make a full, feature-length game called "The Way Back" made in this engine.

Some of the crazy things we wanted to do in this engine were constructed out of non-Euclidean geometry. Basically, non-Euclidean means that you can go forwards but move backwards, turn right but go left, look forwards but see back at yourself, and lots of other mind-bending things.

For example, the "freaky circle" in Thor: Ragnarok was a great example. If you haven't seen it, in one scene, Thor (the main protagonist) is trapped inside of a torus-shaped prison cell. After trying to walk around it, he comes back to where he was unusually fast. His cellmate explains that it isn't like a normal circle, more like "a freaky circle." Freaky circles are exactly what this engine was made to handle.

Some games with non-Euclidean geometry are the Portal games (https://en.wikipedia.org/wiki/Portal_(series)), Antechamber (http://store.steampowered.com/app/219890/Antichamber/), and Project NOR (https://gamejolt.com/games/project-nor/93410).

The engine is special in that it isn't necessarily 2D or 3D. It can be whatever you want; there are almost no fixed parts of the engine. The engine should stay as flexible as possible, even if that means making it very low-level (See [Editing](https://github.com/ShadowlightStudios/shadowlight-engine/wiki/Editing)).

The Shadowlight Engine's base data type is called a [Lump](https://github.com/ShadowlightStudios/shadowlight-engine/wiki/Lumps). Lumps contain assets such as textures, sounds, scripts, and even videos. Through the manipulation of the lumps, scripts can do whatever they want at a very low level.

[Three types](https://github.com/ShadowlightStudios/shadowlight-engine/wiki/Basic-Scripting-Mechanics) of lumps are devoted entirely to scripting. Scripts can manipulate these lumps to make "physical" game objects.
## Changelog
### 11/14/17
Created the repo; uploaded from Visual Studio on Marcus's computer.
To-do: Add the TimeManager and FontManager classes, make a WindowManager.