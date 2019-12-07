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

Under `dist` directory you can find the website after it is compiled by `webpack`.
Under `skeleton` directory you can the boilerplate files for creating a new web service.
Under `src` you can find the source code. Jump to [this](Source-Code-Overview) section if you want to know more.
Under `tests` you can find the tests.


# Source Code Overview

All source code can be found in the `src/` directory.

Every directory under `pages` represents the individual web service page. With the exception of `page-index` which is the landing page of the website.
Each web service page follows the format of `page-<web-service-name>`.

Under `styles` all the scss can be found:
TODO: break down the style directory conventions

Under `js` all javascript can be found:
TODO: break down the javascript directory conventions

Under `assets` you can find images, and icons, and partials.
TODO: should fake data and instructions be found under the `page-<web-service-name>`?
