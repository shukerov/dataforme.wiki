This page points out the weaknesses of dataforme, and things that will be implemented in the near future. 

Crossed off items, have been completed.

Brace yourself that list is going to be long...

# Critical

* ~Go through dev dependencies and remove unused ones...~
* ~The code needs to be analyzed with sonar cloud or similar code climate technology.~
* The documentation is lacking explanation for some parts of the project.
* The tests are inexistant basically.
    * sample zip files need to be generated
    * unzipping and rendering on the page needs to be tested for each web service
* ~The website needs to be GDPR compliant~
    * ~Google Analytics needs to be removed (won't be able to tell what to work on the most)~
    * ~Need to confirm that website doesn't store cookies or any other user data.~
* ~Content on landing page needs to be edited again~
    * ~it needs pictures of reports~
    * ~needs an iconographic with steps~
    * ~needs sample pictures from report~
* Lottie.min.js needs to be installed through webpack not added in js folder
    * this is bad practice as it will be hard to update the library ...
* Report images are inconsistent
  * ~shapes, sizes and box color is not consistent (between Facebook and other instructions).~
  * ~the size of some of the Tinder images is messed up.~
  * need SPECIFIC conventions for the sizing of the instruction images.
* ~Credits page~

# Should have 

* A smarter command than `yarn run new_webservice`. Would speed up the addition of new web services.
    * it should not only copy boilerplate code but fill it in with the web service name
* ~File picker needs some upgrades~
    * ~it should visibly change on file upload~
    * ~it should warn user when file is larger than 4GB (browsers can't handle bigger files safely for now).~
    * ~it should clear report if user has generated one before~
* ~Preview button should only be pressable once~
* ~Facebook report fake data needs to be more complete:~
    * ~the list of ad interests and ad interactions are very scarce now.~
* ~Loading screen needs to be better styled~.
* Report pages need instructions of how to request data deletion
* The navigation is not very user friendly right now...
    * ~needs to be moved to the left hand side~
    * changed to a hamburger
    * needs to hide if user presses outside of nav
    * ~bigger for mobile~
* Use `Faker` or something similar to generate fake data faster.
* Website should have an export report functionality, that can optionally anonymize the data.
* Clock graph needs to be extracted from this project.
* Come up with input and output comments and include them above every function


`CTRL+F //TODO` to finish this list
