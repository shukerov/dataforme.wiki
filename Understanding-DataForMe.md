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
│   │   │   ├── icons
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
* Under `src` directory you can find the source code. Jump to [this](#Source-Code-Overview) section if you want to know more.
* Under `tests` directory you can find the tests.


# Source Code Overview

All source code can be found in the `src/` directory. Quick overview:
* `pages` diretory contains all web service pages, and the index page. [Read More ...](#pages-in-depth)
* `assets` directory contains images, icons, fonts and partials. [Read More...](#assets-in-depth)
* `styles` directory contains all css. This project uses Sass for styling. [Read More...](#styles-in-depth)
* `js` directory containing all javascript files. [Read More...](#javascript-in-depth)

## Pages in depth

Every directory under `pages` represents an individual web service page.
They all folow the format of `page-<web-service-name>`, with the exception of `page-index` which is the landing page of the website.

Every web-service has a
* an `analyzer`
* an `html` file
* a `scss` file for styling 
* an `instructions` directory with images, and instructions for a specific web service. 

