# How to add a new webservice.

Note: None of this is automated yet. Having shell scripts create folders would be nice.

## An overview of the process
1. [Create a folder `page-<webservice>` in src](#initialize).
2. [Create an entrypoint in `webpack.config.js`](#webpack).
3. [Get a `svg` icon and a background color for the webservice](#style).
4. [Add a link to the page on the landing page](#index).

## Initialize
Initialize the webservice by creating a folder in the `src` directory named `page-webservice`. That folder should contain:
* `main.js` - this is page contains the javascript that will run on that webservice page
* `webserviceAnalyzer.js` - this file handles the unzipping and analysis of the given webservice page
* `webservice.html` - this file contains the html for the given webservice
* `webservice.scss` - this file contains the styles for the given webservice
* `instructions` - this directory contains the images and text for the download instructions for the given webservice
* `fake_data.json` - this files contains the fake data that will be used for previewing a report.

To speed up the creation of these files you can run `yarn run new_webservice`. Replace all instances of the word `webservice` with the name of the webservice you are trying to add.

## Webpack
Webpack requires a definition of an entry point to build its internal dependency graph. You can read more about it [here](https://webpack.js.org/concepts/). In the context of this project, what you need to extend the return statement on `line 11`:

```javascript
  ...
  return {
    entry: {
      index: './src/page-index/main.js',
      facebook: './src/page-facebook/main.js',
      spotify: './src/page-spotify/main.js',
      tinder: './src/page-tinder/main.js',
      webservice: './page-webservice/main.js
    },
  ...
```

You also need to extend the `plugin` array with a new `HtmlWebPlugin` instance on `line 86`:

```javascript
  ...
      new HtmlWebPackPlugin({
        template: "./src/page-webserivce/webservice.html",
        chunks: ['webservice'],
        filename: "./webservice.html"
      }),
  ...
```

## Style

Find a nice `svg` icon and add it to `src/assets/images/webservice-icons`. The naming convention for that svg file is `webservice_inline.svg`, where webservice is once again replaced with the name of the webservice you are adding.

To add some color you need to declare global scss variables in `src/assets/styles/_globalvariables.scss`. Here is an example of how to that:
```css
$tinder: linear-gradient(262deg, #ff7854, #fd267d);
$tinder-static: #ff7854;
```

## Index

Finally we will make the new webservice accesible from the landing page. Open `src/page-index/main.js` and add the code below to `line 25`:
```javascript
  ...
  let routes = {
    'facebook': facebook,
    'spotify': spotify,
    'tinder': tinder,
    'webservice': webserivce
  };
  ...
```

### Adding instructions
To add an instruction set the following edits need to be made to `src/js/factories/insFactory.js`.

The 'insns' variable at the top of file needs to be extended with the path of the instructions you are adding.

Example below:
```javascript
  const insns =
  ...
  'spotify': [ 
    {
      image: './step1-web.jpg',
      ins: "Open your browser of choice, and enter 'tinder.com' in the address bar."
    },
    {
      image: './step2-web.jpg',
      ins: "Open your browser of choice, and enter 'tinder.com' in the address bar."
    },
    {
      image: './step3-web.jpg',
      ins: "Open your browser of choice, and enter 'tinder.com' in the address bar."
    }
  ],
  ...
```

Next extend the if else statement on `line 84` in the class constructor like this:
```javascript
   ...
   else if (website === 'spotify') {
      this.imagesPath = require.context('../../images/spotify-instructions', true);
      this.instructions = insns['spotify'];
    }
   ...
```