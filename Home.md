- [Objectives of the fork](#objectives-of-the-fork)
- [Coding guidelines](#coding-guidelines)
  * [Packaging](#packaging)
  * [Coding](#coding)
- [Future evolutions](#future-evolutions)
  * [SQLite](#sqlite)
  * [More robust score keeping and online ranking](#more-robust-score-keeping-and-online-ranking)
  * [More advanced skin capability](#more-advanced-skin-capability)

# Objectives of the fork

* Stability! No bug will be ignored, and this will always be priority number one.
* Open to all contributions. The code will always remain Open Source and we are welcoming both English-speaking and Japanese-speaking contributors.
* Follow Gitadora when possible, but favor simple changes that improve your gaming experience over trying to replicate each Gitadora graphical effect. 
* Suited to beginners as well as experts. This means default options should suit the beginner, but we will keep all advanced options - and add new ones
* Retain compatibility with other DTXMania versions whenever possible, and in particular for DTX format and for skins.

# Future evolutions

## SQLite

The game currently makes heavy usage of ini files, for configuration and for scores.
This makes it impossible to use complex structures and makes it hard to evolve.
We would like to use an embedded SQLite file as persistent storage.
This would make it possible to store configuration and scores per user, and to switch user in the game.
This would move score keeping out of the DTXFiles directories.
This could make it harder to cheat with scores, especially if we add some signing feature.

## More robust score keeping and online ranking

Currently score information is stored in a simple text file which can be modified by anybody. There is no real proof that user did achieve this performance. So it's kind of pointless to even think of an online ranking system like in AL.

We should first keep the scores per-player in a SQLite file, and have a signature mechanism linked to the game version. This mechanism would authenticate that this score was achieved with this specific game version (e.g. NX 01.125) for a specific DTX hash.
When this is in place, we can upload the scores to a central server, only the authenticated scores would be displayed and attached a song based on its hash (as different simfiles may have the same name but very different difficulty).

## More advanced skin capability

Currently, the location where each screen element is displayed is hardcoded in the game code. This lead some DTXMania forks to create a new version of a stage when a new Gitadora version was released, with a lot of code duplication.
A much better alternative would be move as much display logic from the code to the Skin itself.
We could have a skin config file (Skin.xml) in the skin directory, where the coordinates of each panel could be defined, overriding the one from the source code. It could also be possible in the skin to completely hide some panel.
This would give much more freedom to Skin makers, and make the DTXMania code more maintainable.