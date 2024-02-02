# Branching Model

The repo has 3 branches, their intended uses are:

* [develop](https://github.com/supernovatabletop/supernova/tree/develop)  - for developing functionality
* [data](https://github.com/supernovatabletop/supernova/tree/data) - for adding data, like players, rankings and pairings in organized commits
* [main](https://github.com/supernovatabletop/supernova/tree/main) this is essentially the production environment. Github will try to build and deploy the site from here whenever a push is made to this branch. So pushing to this branch directly affects the productive site. Handle with care and **try to bundle changes into larger commits rather than multiple smaller pushes**, as these trigger a build every time.
* [gh-pages](https://github.com/supernovatabletop/supernova/tree/gh-pages) - **do not touch this branch!** It is used by the [custom github action pipeline](https://github.com/supernovatabletop/supernova/blob/main/.github/workflows/jekyll-github-pages.yml) for deployment.

# File Structure

The only points of the file structure that should be needed to touch in order to add data to the site are:
```
├── _data - data files
|   ├── pairings - pairing data in .csv format. Pairing and ranking pages use this for automatic generation.
|   ├── phases.yml - phases are defined in this file. Phase data is used throughout the website.
|   ...
├── _pages - all pages are found here. Text on these pages, like locations.md can be directly edited here.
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