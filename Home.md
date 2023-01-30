This wiki explains how to use the [supernova site](https://supernovatabletop.github.io/supernova/). Mainly how to add and maintain the data displayed on it.

# Branching Model

The repo has 3 branches, there intended uses are:

* [main](https://github.com/supernovatabletop/supernova/tree/main) - for developing functionality
* [data](https://github.com/supernovatabletop/supernova/tree/data) - for adding data, like players, rankings and pairings in organized commits
* [gh-pages](https://github.com/supernovatabletop/supernova/tree/gh-pages) - this is essentially the production environment. Github will try to build and deploy the site from here whenever a push is made to this branch. So pushing to this branch directly affects the productive site. Handle with care!

# Adding Data

## File Structure

The only points of the file structure that should be needed to touch in order to add data to the site are:

├── [_pairings](https://github.com/supernovatabletop/supernova/tree/main/_pairings) - all pairings go here. One markdown file per pairing.  
├── [_players](https://github.com/supernovatabletop/supernova/tree/main/_players) - all players go here. One markdown file per player.  
├── [_rankings](https://github.com/supernovatabletop/supernova/tree/main/_rankings) - all rankings go here. One markdown file per ranking.  
├── assets - assets used for the site  
|   ├── [armylists](https://github.com/supernovatabletop/supernova/tree/main/assets/armylists) - armylists for the players go here and get referenced in the player pages.  
|   └── [images](https://github.com/supernovatabletop/supernova/tree/main/assets/images) - all images for the site go here. Player images are referenced in the player pages.  

It should be easy enough to follow the existing examples, but I will explain how to add a new player as this is the most "complex" type of data:

1. Checkout the [data](https://github.com/supernovatabletop/supernova/tree/data) branch
2. Add player army list files to assets/armylists
3. Add player images to assets/images
4. Add new markdown file to _players and edit it accordingly. Follow the existing file, to get it working. Especially the front matter, identifiable by the "---" is important for jekyll parsing.
(5. Optionally repeat steps 2 - 4)
6. Make a commit  
   `git add .`  
   `git commit -m "Commit message`  
7. push to [data](https://github.com/supernovatabletop/supernova/tree/data) branch
8. merge [data](https://github.com/supernovatabletop/supernova/tree/data) branch into [gh-pages](https://github.com/supernovatabletop/supernova/tree/gh-pages)
9. Done! If everything was done right, the new player should show up on the overview player page.
