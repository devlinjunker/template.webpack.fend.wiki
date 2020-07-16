**NOTE: Any manual changes to Github Wiki will be overwritten by push (PR merged) to `master` branch**

These files should updated whenever we merge to master, and be in sync between:
 - The README files in the repo,
 - The [Github Wiki](https://github.com/devlinjunker/template.webpack.fend/wiki), and
 - The [generated doc site](https://devlinjunker.github.io/template.webpack.fend/manual/index.html) served
    when running the server and on github pages

This project uses a Github Action to accomplish this. The action is executed on merge to the `master` branch
and defined inside of the `./.github/workflows/` directory([github](https://github.com/devlinjunker/template.webpack.fend/tree/master/.github/workflows))
(along with all other github actions) that creates a commit to update the docs directory on github and then
calls a script in the `scripts/actions` directory([github](https://github.com/devlinjunker/template.webpack.fend/tree/master/scripts/actions)).

The script retrieves the following markdown files (defined in `./.esdoc.json`) and copies them to a temporary
directory, then uses the [wiki-page-creator-action](https://github.com/marketplace/actions/wiki-page-creator-action)
to update the Github wiki.

### Table of Contents

- [Setup](00-setup) - dependencies and how to install and start development (eventually production?)
- [Entry](01-entry) - How Javascript Bundles are defined and files that can be included
- [HTML](02-html) - How HTML files are created and the processes we use to ensure quality
- [CSS](03-css) - CSS Normalization, Processing and Frameworks
- [Images](04-img) - Including images and SVG icons from free library
- [Helpers](05-helpers) - Javascript Helper Classes and Code that is used in the project
- [Static HTML Components](06-static) - HTML Components that are generated during the build process
- [Dynamic HTML Components](07-components) - HTML/JS Components that are created with Handlebars dynamically during runtimes
- [Github Actions](08-scripts) - Notes about Actions run on to ensure quality
- [Testing](09-test) - How testing is configured and how to run tests
- [Custom Webpack Loaders](10-loaders) - Explaining how we configure webpack loaders to generate the application



.
