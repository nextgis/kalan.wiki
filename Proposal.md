How does it work:

* Tiny backend accepts Web Map links (clean url or permalink, with params)
* FantonJS:
  * checks if link is cached, if yes returns the png
  * if not opens link in internal browser and makes screenshot with Web map div
* Result is returned and cached for a day.


Notes:
* preseed when clicked on Permalink
* possible only for public maps
* may be add some text or graphics on top of the screenshot