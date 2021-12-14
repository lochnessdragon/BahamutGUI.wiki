## Why did I write Bahamut GUI?
Simply put, I was fed up with other gui alternatives out there. Qt had archaic licensing/devloping issues (i.e. either pay for a license or add to the project), electron js was slow and took up too much memory (blame chrome) and wxWidgets and gtk+ were too hard to set up. (GTK required tons of random libraries on linux).

So I decided I could write my own.

## What niche is BahamutGUI designed to fill?
I don't want BahamutGUI to become an overly bloated project. We (the library programmers) shouldn't have to provide functions for literally every use case. I'm writing a UI library, not a game engine, not an image loader, not a video player. However, BahamutGUI is built to be extensible. In a perfect world, every single component would be able to be swapped out and modified. For example, you can write new components extending old components using an easy graphics api, and you can implement backends for the graphics api for any kind of working environment.