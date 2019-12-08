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
* `pages` diretory contains all web service pages, and the index page. [Read More ...](#pages-in-depth)
* `assets` directory contains images, icons, fonts and partials. [Read More...](#assets-in-depth)
* `assets/styles` directory contains all css. This project uses Sass for styling. [Read More...](#styles-in-depth)
* `js` directory containing all javascript files. [Read More...](#javascript-in-depth)

## Pages in depth

Every directory under `pages` represents an individual web service page.
They all folow the format of `page-<web-service-name>`, with the exception of `page-index` which is the landing page of the website.

Every web-service has:
* `webserviceAnalyzer.js` file which handles the unzipping and analysis of the zip files.
* `webservice.html` file which contains the markup for the given web service.
* `webservice.scss` file for page-specific styles. 
* `main.js` file which loads the instructions and orchestrates the rendering.
* `/instructions` directory that contains images, and a `.json` file with written instructions. 

## Assets in depth

The assets folder is very standart.

All images can be found under `images`, they are further broken down into:
* `logos` directory containing webservices logos.
* `report-icons` directory containing `svg` icons for the report pages.
* `components` directory containing images for js components. For example the arrows for instructions, or the tooltip images.

The `partials` directory contains html markup that repeats across different pages. Currently that is the navigation, footer and header markup.

## Styles in depth

The `styles` directory follows the following conventions:
* `components` contains styles for components. E.g. `navbar.scss` has the styles for the navigation.
* `abstracts` contains sass tools, variables, mixins and other config files. E.g. `_globalvariables.scss` file containg all global variables can be found here.
* `fonts` contains font types for the website.

In the root of styles one can find the `_normalize.scss` and `main.scss`, where `main.scss` contains the application wide style rules.

## Javascript in depth

