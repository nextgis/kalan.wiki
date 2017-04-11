How does it work:

* Tiny backend accepts Web Map links (clean url or permalink, with params)
* PhantomJS:
  * checks if link is cached, if yes returns the png
  * if not opens link in internal browser and makes screenshot with Web map div
* Result is returned and cached for a day.


Notes:
* preseed when clicked on Permalink
* possible only for public maps
* may be add some text or graphics on top of the screenshot

Timeout is a potential issue for the first visitor of the map. After link is published the very first time the map redraw might take a while:

* Need to check how much time it takes
* Need to check if Facebook and alike might ban the image/request if it takes too long to render first time the first time thus hurting others