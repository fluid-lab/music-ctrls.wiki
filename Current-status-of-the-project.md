## Community bounding period

* The initial implementation of the knob component
* The initial implementation of the piano component
* Basic test cases for verifying styles
* Added build scripts using grunt
* Added demo pages.
* Other contributions 
   * https://github.com/fluid-project/infusion/pull/677
   * https://github.com/fluid-project/infusion/pull/675

## 25/05/2016

* Updated demo pages to be accessed via github.io
   * http://dinukadesilva.github.io/music-ctrls/demo/knob.html 
   * http://dinukadesilva.github.io/music-ctrls/demo/piano.html
* Added the demo pages into github.io
* Remaining work in https://github.com/fluid-project/infusion/pull/677

 ### notes
* [bug] There are some unusual characters showing in the knob controller when testing in firefox.
* [feature] User should be able to click on the ring and hit the value in knob.
* Need to maintain a blog or a wiki to keep a track of the GSOC project

## 01/06/2016

* Code refactoring in knob controller
* Added grunt-contrib-concat to make the development work easier
* Refactoring in the project file structure
* Updated the Documentation
* Remaining work in https://github.com/fluid-project/infusion/pull/677

 ### notes

* There should have a some kind of a indication when the value is 0 or 100
* There should have a note how to operate these components.
	suggestions:- 
		* showing an html tool-tip which is external to the svg because, the tool-tip should be not get smaller or larger when the controller size is changed
		* showing a generalized message for all the controllers(same as notifications in google drive)
* Need to improve accessibility in the piano
	* when the highlighted area is moved
	* to identify what are the mapping keyboard keys are
* Touch support is needed for knobs

## 10/06/2016

* Added d3.js to the project to make the svg manipulation easier. 
* Refactored the project after adding d3.js.
* Enabling the knob to recognize the value by the angle. (Using d3.js)

## 15/06/2016

* Improvements in the knob
      * Added the highlighting for mouse event activation
      * Refactoring
* Added d3.js into the piano
* Enabling key pressing in the piano
* Enabling dragging in the piano (glissando)
* refactored the piano controller code base.
