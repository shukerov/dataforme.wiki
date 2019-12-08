This page points out the weaknesses of dataforme, and things that should be implemented in the near future. 


Brace yourself that list is going to be long...


* go through dev dependencies and remove unused ones...
* file picker needs to be improved
    * it should visibly change on file upload
    * it should warn user when file is larger than 4GB (browsers can't handle bigger files safely for now).
    * it should clear report if user has generated one before
* preview button should only be pressable once
* content on landing page needs to be edited again
    * it needs pictures of reports
    * needs an iconographic with steps
    * needs sample pictures from report
* website needs to be GDPR compliant
    * option 1 - remove Google Analytics (won't be able to tell what to work on the most)
    * option 2 - add popups :( (it will be annoying for the user
* Report loading page needs some better styling very badly.
* Report pages need instructions of how to request data deletion
* The navigation is not very user friendly right now...
    * needs to be moved to the left hand side
    * changed to a hamburger
    * bigger for mobile
* The code needs to be analyzed with sonar cloud or similar code climate technology.
* The tests are inexistant basically.
    * sample zip files need to be generated
    * unzipping and rendering on the page needs to be tested for each web service
* A smarter command than `yarn run new_webservice`. Would speed up the addition of new web services.
    * it should not only copy boilerplate code but fill it in with the web service name
* Use `Faker` or something similar to generate fake data faster.
* website should have an export report functionality, that can optionally anonymize the data.
* Facebook report fake data needs to be more complete:
    * the list of ad interests and ad interactions are very scarce now.
* Clock graph needs to be extracted from this project.
* Lottie.min.js needs to be installed through webpack not added in js folder
    * this is bad practice as it will be hard to update the library ...
* Come up with input and output comments and include them above every function
* Report images are inconsistent
  * shapes, sizes and box color is not consistent (between Facebook and other instructions).
  * the size of some of the Tinder images is messed up.
  * need SPECIFIC conventions for the sizing of the instruction images.
* `CTRL+F //TODO` to finish this list
