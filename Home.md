This wiki explains how to use the [supernova site](https://supernovatabletop.github.io/supernova/). Mainly how to add and maintain the data displayed on it.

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

# Adding Data

## Asset Naming

The site generation relies on a naming convention for its assets which looks as follows:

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

## Pairing Data

Pairing data consists of csv tables, each representing a single round of the league. Here the matchups for that round are defined alongside some values for scoring purposes. One row represents one pairing.

### Structure

| player_a | player_b    | present_a | present_b | painted_a | painted_b | score    | winner   |
|----------|-------------|-----------|-----------|-----------|-----------|----------|----------|
| army     | justcoco666 | true      | true      | true      | false     | 40:50    | army     |
| stardewd | bennz       | true      | true      | false     | true      | 0:10     | stardewd |

Each csv file must contain a header row at the top which has to contain all of the fields that are shown here. These are:

* **player_a**: player a of the pairing. The name has to correspond to an existing markdown file in _players/. For example: if you write 'keksbroesel' here, there has to be a file named 'keksbroesel.md' in _players/.
* **player_b**: player b of the pairing. Same rules as with player_a.
* **present_a**: has to be 'true', 'false' or 'empty' (empty = 'false'). This field indicates if player a showed up for the match.
* **present_b**: has to be 'true', 'false' or 'empty' (empty = 'false'). This field indicates if player b showed up for the match.
* **painted_a**: has to be 'true', 'false' or 'empty' (empty = 'false'). This field indicates if player a painted his/her army.
* **painted_b**: has to be 'true', 'false' or 'empty' (empty = 'false'). This field indicates if player b painted his/her army.
* **score**: the game score. This field will be displayed on the coresponding pairing page. Its informational only.
* **winner**: has to be either player_a or player_b. Writing a different player here will result in errors.

The fields 'player_a' and 'player_b' are mandatory and have to be filled for every line(pairing). All other fields are optional and can be filled in as the data becomes available. The scoring on the correspondent ranking page will update automatically to reflect these values.

### Scoring

A player can achieve up to 3 points per pairing as follows:

* 1 point for showing up and playing the match (indicated by 'present_a' or 'present_b')
* 1 point for painting his/her army (indicated by 'painted_a' or 'painted_b')
* 1 point for winning the match (indicated by 'winner')

### Example

As mentioned these files need to be in csv format (comma seperated values). You can use programs such as MS Excel, Google Sheets or LibreOffice to export to csv format. To see an example how a pairing file should look like, see [the one for phase 1](https://raw.githubusercontent.com/supernovatabletop/supernova/main/_data/pairings/phase1.csv)

## Phases

For every phase of the league please add an entry to _data/phases.yml like so:
```
1:
  name: Phase I                     <- name of the phase
  points: 500                       <- how many points the participating players armies need to have
  mission:                          <- the mission that is beeing played in that phase (optional)
  time_frame: Monat 1 (Jänner 2023) <- when the phase was/is beeing held (optional)
  paring_data: phase1               <- the pairing data containing the matchups and scoring data for this phase. Names has to correspnd to a csv file in 
                                       _data/pairings/ for example 'phase1.csv'.
2:
  name: Phase II
  points: 750
  mission: "Incursion Mission 13: Desperate Raid (Arks of Omen)"
  time_frame: Monat 2 (Februar 2023)
  paring_data: phase2
```

## Player Pages

### Naming

It is essentially irrelevant how player files are named, but the names have to correspond to the names used in the pairing data.
Thus it makes sense to use a uniform nickname for players and their filenames. For example: keksbroesel.md.

### Layout

Player pages rely heavily on automatic page generation, so only basic data has to manually be set for every player. For every player there has to be a markdown file in _players that follows the following structure:

```
---
layout: player           <- do not change
name: Felix "Keksbrösel" <- display name of the player
army: Raven Guard        <- army name
discord: Keksbrösel#9589 <- discord handle
filename: keksbroesel    <- this is the name that has to correspond to the filenames in assets for instance 500_keksbroesel.txt
phases: [1, 2]           <- A list of phases this players takes part in. has to match phases in _data/phases.yml.
---
Description here.
```
On the final output page there will be a section for every phase in the phases variable.

## Example - Checklist for introducing a new phase

To illustrate how to add data to the website I will provide a checklist for a common use case: Introducing a new phase to the page:

1. Checkout the [data](https://github.com/supernovatabletop/supernova/tree/data) branch
2. Add player army list files to assets/armylists - mind the naming convention!
3. Add player images to assets/images - mind the naming convention!
4. (Optionally add player avatars to assets/images/avatars - mind the naming convention!)
5. Update all existing players that will participate in the new phase. Add the new phase to their phases list. Example: 
```
phases: [1,2,4] <- phase 4 is the new phase in this example
```
6. If there are any new players: Add new markdown file to _players and edit it accordingly. Follow the section [Player Pages](https://github.com/supernovatabletop/supernova/wiki#player-pages).
7. Add a csv file to _data/pairings representing this phases paring data. Follow the section [Pairing Data](https://github.com/supernovatabletop/supernova/wiki#pairing-data).
8. Update phases.yml in _data/ by adding the new phase:
```
4:
  name: Phase IV
  points: 1250
  mission: "Strike Force Mission 33: Secure Missing Artefacts (Arks of Omen)"
  time_frame: Monat 4 (April 2023)
  paring_data: phase4
```
9. Add a new markdown file to _parings/ for the new phase. See the [existing ones](https://github.com/supernovatabletop/supernova/tree/main/_pairings) for reference.
10. Add a new markdown file to _rankings/ for the new phase. See the [existing ones](https://github.com/supernovatabletop/supernova/tree/main/_rankings) for reference.
11. Make a commit  
   `git add .`  
   `git commit -m "Commit message`  
Or use VS Code or whatever tool you prefer.
12. push to [data](https://github.com/supernovatabletop/supernova/tree/data) branch
13. merge [data](https://github.com/supernovatabletop/supernova/tree/data) branch into [main](https://github.com/supernovatabletop/supernova/tree/main)
14. Done! If everything was done right, the website should update and show the new data.
