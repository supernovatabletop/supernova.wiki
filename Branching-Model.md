# Branching Model

The repo has 3 branches, their intended uses are:

* [develop](https://github.com/supernovatabletop/supernova/tree/develop)  - for developing functionality
* [data](https://github.com/supernovatabletop/supernova/tree/data) - for adding data, like players, rankings and pairings in organized commits
* [main](https://github.com/supernovatabletop/supernova/tree/main) this is essentially the production environment. Github will try to build and deploy the site from here whenever a push is made to this branch. So pushing to this branch directly affects the productive site. Handle with care and **try to bundle changes into larger commits rather than multiple smaller pushes**, as these trigger a build every time.
* [gh-pages](https://github.com/supernovatabletop/supernova/tree/gh-pages) - **do not touch this branch!** It is used by the [custom github action pipeline](https://github.com/supernovatabletop/supernova/blob/main/.github/workflows/jekyll-github-pages.yml) for deployment.
