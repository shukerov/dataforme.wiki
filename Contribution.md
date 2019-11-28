uh - oh this is not really planned out yet.

# Summary of whats needed:
* branch to develop in
* how to run tests
* how to set up things locally for development
* how to add a new webservice
1. Create page-<service-name> folder in source
2. Create a main.js and index.html for <service-name>
3. Create a scss file for <service-name> and put it in // TODO
4. Create a <service-name> analyzer that extends baseAnalyzer
5. Create a folder under `images/<service-name>-insturctions`

# How to add a new webservice.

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

### Finally...
Boiler plate for `src/page-<webservice-name>/main.js`

```javascript
// JS imports:
import { NavBar } from '../js/components/navBar.js';
import { FilePicker } from '../js/components/filePicker.js';
import { reportFactory } from '../js/factories/reportFactory.js';
import { insFactory } from '../js/factories/insFactory.js';

// CSS imports:
import '../styles/spotify.scss';
import website_icon from '../images/icons/spotify_inline.svg';

let instructions = new insFactory('spotify', document.getElementById('instructions-container'));
let rRender = new reportFactory('red');
let nBar = new NavBar();
let fPicker = new FilePicker(rRender.reportContainer);
// let analyzer = new TinderAnalyzer(renderReport);

let websiteIcon = document.getElementById('website-icon');
websiteIcon.innerHTML = website_icon;

// TODO: refactor as helper
let previewBtn = document.getElementById('nav-preview-item');
previewBtn.onclick = () => {
  renderReport(true);
};

kickStartReport();

function kickStartReport() {
  if (!DEBUG_MODE) {
    fPicker.onUpload((file) => { analyzer.init(file) });
  }
  else {
    renderReport(true);
  }
}

function renderReport(fakeData) {
}
```
# info for stage and deployment process...