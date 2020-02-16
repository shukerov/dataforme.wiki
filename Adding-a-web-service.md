**Note**: None of this is automated yet. Having scripts to create boilerplate files would be nice. There is a package.json command
that will copy all skeleton files, but it is up to the user to change names and etc. Since the project is already dependent on Node.js in development,
writing JS scripts to automate that process would be great.

To run the current basic command use:
```
yarn run new_webservice

// this basic command will just does the following under the hood
cp -r ./skeleton/ src/pages/page-webservice
``` 

## An overview of the process
1. [Create a folder `page-<webservice>` in src](#initialize).
2. [Create an entry point in `webpack.config.js`](#webpack).
3. [Get a `svg` icon and a background color for the web service](#style).
4. [Add a link to the page on the landing page](#index).

## Initialize
Initialize the web service by creating a folder in the `src` directory named `page-webservice`. That folder should contain:
* `main.js` - this is page contains the javascript that will run on that web service page
* `webserviceAnalyzer.js` - this file handles the unzipping and analysis of the given web service page
* `webservice.html` - this file contains the html for the given web service
* `webservice.scss` - this file contains the styles for the given web service
* `instructions` - this directory contains the images and text for the download instructions for the given web service
* `fake_data.json` - this files contains the fake data that will be used for previewing a report.

The majority of the code you need to add is contained the files above. This [commit](https://github.com/shukerov/dataforme/commit/8c6fcb0fd7a652f7461cf3798581ab776ca4fced) of me adding `Instagram` as a we service might be helpful.

To speed up the creation of these files you can run `yarn run new_webservice`. Replace all instances of the word `webservice` with the name of the web service you are trying to add.

## Webpack
Webpack requires a definition of an entry point to build its internal dependency graph. You can read more about it [here](https://webpack.js.org/concepts/). In the context of this project, what you need to extend the return statement on `line 11` in the file `webpack.config.js`:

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

Find a nice `svg` icon and add it to `src/assets/images/webservice-icons`. The naming convention for that svg file is `webservice_inline.svg`, where web service is once again replaced with the name of the web service you are adding.

To add some color you need to declare global scss variables in `src/assets/styles/_globalvariables.scss`. Here is an example of how to that:
```css
$tinder: linear-gradient(262deg, #ff7854, #fd267d);
$tinder-static: #ff7854;
```

## Index

Finally we will make the new web service accessible from the landing page. Open `src/page-index/main.js` and add the code below to `line 25`:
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
To add an instruction set, add the web service to `src/js/constants.js` like so:
```javascript
...
const WEBSITES = ['facebook', 'spotify', 'tinder', 'webservice'];
...
```

Next extend the if else statement on `line 84` in the class constructor like this:

```javascript
   ...
    else if (website === 'webservice') {
      ins_context = require.context('../../page-webservice/instructions', true);
    }
   ...
```

Finally add your images under `src/page-webservice/instructions` and don't forget to update `src/page-webservice/instructions/instructions.json`. That file associates the written instruction with the image. You can use html tags in the written instructions.
