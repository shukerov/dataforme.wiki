This page includes a basic overview of how the code in the DataForMe repo is structured.

# Directory Structure
Once you clone this repo, the directory structure should look something like this:
```
├── dist
├── skeleton
│   └── instructions
├── src
│   ├── assets
│   │   ├── animations
│   │   ├── images
│   │   │   ├── components
│   │   │   ├── logos
│   │   │   └── report-icons
│   │   ├── partials
│   │   └── styles
│   │       ├── abstracts
│   │       ├── components
│   │       └── fonts
│   ├── js
│   │   ├── analysis
│   │   ├── clock-chart
│   │   │   └── style
│   │   ├── components
│   │   ├── factories
│   │   └── zip-js-modified
│   └── pages
│       ├── page-index
│       ├── page-facebook
│       │   └── instructions
│       ├── page-spotify
│       │   └── instructions
│       └── page-tinder
│           └── instructions
└── tests
```

* Under `dist` directory you can find the website after it is compiled by `webpack`.
* Under `skeleton` directory you can the boilerplate files for creating a new web service.
* Under `tests` directory you can find the tests.
* Under `src` directory you can find the source code. The section below describes the source code in more detail.


# Source Code Overview

All source code can be found in the `src/` directory. Quick overview:
* `pages` directory contains all web service pages, and the index page. [Read More ...](#pages-in-depth)
* `assets` directory contains images, icons, fonts and partials. [Read More...](#assets-in-depth)
* `assets/styles` directory contains all css. This project uses Sass for styling. [Read More...](#styles-in-depth)
* `js` directory containing all javascript files. [Read More...](#javascript-in-depth)

## Pages in depth

Every directory under `pages` represents an individual web service page.
They all follow the format of `page-<web-service-name>`, with the exception of `page-index` which is the landing page of the website.

Every web service has:
* `webserviceAnalyzer.js` file which handles the unzipping and analysis of the zip files.
* `webservice.html` file which contains the markup for the given web service.
* `webservice.scss` file for page-specific styles. 
* `main.js` file which loads the instructions and orchestrates the rendering.
* `/instructions` directory that contains images, and a `.json` file with written instructions. 

The `webserviceAnalyzer.js` is responsible for extracting the zip file, manipulating the data and storing it as a javascript object. 
`main.js` then renders the prepared data with the help of `reportFactory.js`.

## Assets in depth

The assets folder is very standard.

All images can be found under `images`, they are further broken down into:
* `logos` directory containing web services logos.
* `report-icons` directory containing `svg` icons for the report pages.
* `components` directory containing images for js components. For example the arrows for instructions, or the tooltip images.

The `partials` directory contains html markup that repeats across different pages. Currently that is the navigation, footer and header markup.


## Styles in depth

The `styles` directory follows the following conventions:
* `components` contains styles for components. E.g. `navbar.scss` has the styles for the navigation.
* `abstracts` contains sass tools, variables, mixins and other config files. E.g. `_globalvariables.scss` file contains all global style variables.
* `fonts` contains font types for the website.

In the root of styles one can find the `_normalize.scss` and `main.scss`, where `main.scss` contains the application wide style rules.


## Javascript in depth
```
js
├── analysis
│   ├── analyzerHelpers.js
│   ├── baseAnalyzer.js
│   └── cbChain.js
├── components
│   ├── filePicker.js
│   ├── loadScreen.js
│   ├── navBar.js
│   └── toolTip.js
├── factories
│   ├── chartFactory.js
│   ├── insFactory.js
│   └── reportFactory.js
├── constants.js
├── helpers.js
├── lottie.min.js
├── clock-chart
│   ├── clock_graph.js
│   ├── constants.js
│   ├── draw-utils.js
│   └── style
│       └── graph-wrapper.scss
└── zip-js-modified
    ├── deflate.js
    ├── inflate.js
    ├── zip-fs.js
    ├── zip.js
    └── z-worker.js
```

The `analysis` directory contains `baseAnalyser`, and helpers. Individual web service analysers extend this `baseAnalyser`.
The `baseAnalyser` is a tiny wrapper over [zip.js](https://github.com/gildas-lormeau/zip.js), which makes working with this library a little bit easier.
With the help of `cbChain.js`, the callback chains are abstracted, and code is much easier to follow. 

`zip.js` was written years ago, it doesn't take advantage of `async` or classes.
To make it more compatible with this project, it was slightly modified to use ES6 classes instead of IIFEs.
You can find the edited library in the `zip-js-modified` directory. If people are interested in the project, I will try to rewrite the library, so that
callback hell is avoided all together.

The `components` directory contains components, that are reused by different web services. Currently the list is pretty small:

* `filePicker.js` - contains logic for the file picker component
* `loadScreen.js` - contains progress bar logic
* `navBar.js` - contains navigation bar logic 
* `toolTip.js` - contains tool tip logic

The `factories` directory contains javascript that generates repeated content.
* `chartFactory.js` - generates charts for reports.
* `reportFactory.js` - generates a report consisting of subreports. This factory also contains a `chartFactory`.
* `insFactory.js` - generates instructions.

The `reportFactory` is best explained with visual examples. Refer to this [page](Report-Factory) for more information.

Finally `clock-chart` contains code for the following graph. This should really be stripped out of this project and imported through webpack as denoted in the [Why this project SUCKS section](why-this-project-sucks).
