# Joomla Playground: toolbar previews

Temporary previews of a collapsible toolbar for the [Joomla Playground](https://github.com/joomla-projects/joomla-playground),
for [pull request 103](https://github.com/joomla-projects/joomla-playground/pull/103). Not the official playground.

**Try them:** https://hermanpeeren.github.io/joomla-playground-toolbar-preview/

| Folder | What | Source |
|---|---|---|
| `brian/` | The pull request as Brian Teeman made it | commit `939ca8a` of the pull request |
| `tab/` | Brian's tab, labelled “Show Playground Toolbar”: slides, remembers the choice, opens for an error | the same commit with `tab.patch` |
| `improved/` | Slim strip, slides, remembers the choice, opens for an error | the same commit with `improved.patch` |

Each folder is a production build (`npm run web:build`) with only the default Joomla version, to stay within the 1 GB
of GitHub Pages. Another toolbar idea can go in a folder of its own.

License: GPL-2.0-or-later, as the Joomla Playground.
