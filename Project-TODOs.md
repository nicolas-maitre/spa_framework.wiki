(to report to the github issues)
ok - separate core framework files from client editable files.
- separate template from root.html
- translator (1 file per language + default option)
- remove same page check in pagesManager
- loadView should be the same method for future adapters.
- move adapters out of builder
- register adapters in adapters.js
- dynamic page styles + style in pageOption
- implement page aliases
- add dynamic load and unload of adapter lists (will need to solve the problem of direction)