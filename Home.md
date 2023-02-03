This wiki explains how to use the [supernova site](https://supernovatabletop.github.io/supernova/). Mainly how to add and maintain the data displayed on it.

# Branching Model

The repo has 3 branches, their intended uses are:

* [main](https://github.com/supernovatabletop/supernova/tree/main) - for developing functionality
* [data](https://github.com/supernovatabletop/supernova/tree/data) - for adding data, like players, rankings and pairings in organized commits
* [gh-pages](https://github.com/supernovatabletop/supernova/tree/gh-pages) - this is essentially the production environment. Github will try to build and deploy the site from here whenever a push is made to this branch. So pushing to this branch directly affects the productive site. Handle with care!

# File Structure

The only points of the file structure that should be needed to touch in order to add data to the site are:
```
├── _data - data files - especially phases.yml is important for defining league phases
├── _pairings - all pairings go here. One markdown file per pairing.  
├── _players - all players go here. One markdown file per player.  
├── _rankings - all rankings go here. One markdown file per ranking.  
└── assets - assets used for the site  
    ├── armylists
    |   ├── 500 - 500 pt army lists for players.
    |   ├── 750 - 750 pt army lists for players. 
    |   ...
    └── images - image files for the page and players
        ├── avatars - player avatars.
        ├── 500 - 500 pt army images for players.
        ├── 750 - 750 pt army images for players. 
        ...
```

# Adding Data

## Naming

The site generation relies on a naming convention which looks as follows:

* armylists: 
```
[points]_[player_filename].txt or [points]_[player_filename].rosz.
```
Example: 500_keksbroesel.txt
* army images: 
```
[points]_[player_filename]_image and can be .jpg or .png files.
```
Example: 500_keksbroesel_image.jpg
* avatars: 
```
[player_filename]_avatar and can be .jpg or .png. 
```
Example: keksbroesel_avatar.jpg

It is important that these conventions are strictly followed or site generation won't work.
The files also have to be put into the correct folders, for example 500_keksbroesel.txt has to be put into /assets/armylists/500.

## Phases

For every phase of the league please add an entry to _data/phases.yml like so:
```
1:
  name: Phase I
  points: 500
2:
  name: Phase II
  points: 750
```

## Player pages

Player pages rely heavily on automatic page generation, so only basic data has to manually be set for every player. For every player there has to be a markdown file in _players that follows the following structure:

```
---
layout: player - do not change
name: Felix "Keksbrösel" - display name of the player
army: Raven Guard - army name
discord: Keksbrösel#9589 - discord handle
filename: keksbroesel - this is the name that has to correspond to the filenames
in assets for instance 500_keksbroesel.txt
phases: [1, 2] - A list of phases this players takes part in. has to match phases in _data/phases.yml.
---
Description here.
```
On the final output page there will be a section for every phase in the phases variable.

## Example

It should be easy enough to follow the existing examples, but I will explain how to add a new player as this is the most "complex" type of data:

1. Checkout the [data](https://github.com/supernovatabletop/supernova/tree/data) branch
2. (Optionally add player army list files to assets/armylists - mind the naming convention!)
3. (Optionally add player images to assets/images - mind the naming convention!)
4. (Optionally add player avatar to assets/images/avatars - mind the naming convention!)
5. Add new markdown file to _players and edit it accordingly. Follow the section [Player pages](https://github.com/supernovatabletop/supernova/wiki#player-pages).
6. (Optionally repeat steps 2 - 4)
7. Make a commit  
   `git add .`  
   `git commit -m "Commit message`  
8. push to [data](https://github.com/supernovatabletop/supernova/tree/data) branch
9. merge [data](https://github.com/supernovatabletop/supernova/tree/data) branch into [gh-pages](https://github.com/supernovatabletop/supernova/tree/gh-pages)
10. Done! If everything was done right, the new player should show up on the overview player page.
