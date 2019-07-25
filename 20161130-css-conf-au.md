# CSS Conf AU 2016

## 30th November 2016

[schedule](http://2016.cssconf.com.au/)
[youtube](https://www.youtube.com/watch?v=skzcEKewOwc)

### 1: Ally Long—Human Compatibility Error: How novice tech users in West Africa respond to your fancy CSS

[twitter](https://twitter.com/allyelle)

* Works for eHealth Africa
* Human-centered design paramount
 * Ebola tracking of patients, locations
 * Polio vaccination, identify blackspots
 * Sleeping sickness surveillence
* Mobile apps + dashboard
* No typical user
* Affluent computer users
 * Charge phone via generator etc as no power at home
 * Huawei, Lenovo, LG phones, Android, sturdy/rugged covers
 * Few iPhones
 * Lack of connectivity
 * Broadband uncommon
 * Data is expensive
 * Offline first
 * 2 hours to charge phone via generator, 4 for solar panels
 * Find touch easier than laptops
* If elements are offscreen, then they arent discoverable
 * Users dont know how to scroll
 * Wizard-style interfaces instead as buttons are always visible
 * Q + A style
* Avoid concealed elements
 * Select element is common example
 * Present fully expanded options
* Proper affordance
 * Make buttons depressed, raised etc
* People will exercise options to see what they do
 * Give undo options
* Dont use animation in form input elements
* Animations to describe spatial model are good
* Borrow design from Facebook, Whatsapp, Gmail
   

### 2: Ally Palanzi—Accessibility matters. Let's do something about it

[twitter](https://twitter.com/mylifeasalllly)
[www](http://allypalanzi.com/)
[slides](http://allypalanzi.com/a11y/slides/#/)

* Works at VoxMedia: The Verge
* [a11y](http://a11yproject.com/)
* Adopt [WCAG](https://www.w3.org/WAI/intro/wcag.php)
* Difficult to tell which disabilities users are experiencing
* [VoxMedia guidelines](http://accessibility.voxmedia.com/)
* Significant contrast
* Indicate important info using more than color
* Use semantic HTML
* HTML landmarks, role attribute
* Never remove focus states from elements
* Alt text for images
* area-hidden = true
* area-labelledby for svg
* Allow viewport zooming
* Support keyboard nav
* Testing
 * [Tota11y bookmarklet](http://khan.github.io/tota11y/)
 * [Color contrast analyzer](https://github.com/ThePacielloGroup/CCA-OSX)
 * [axe-core](https://github.com/dequelabs/axe-core)


### 3: Michael Rog—Getting 'Up To Speed' with Accelerated Mobile Pages

[twitter](https://twitter.com/michaelrog)
[www](http://michaelrog.com/)
[michael@michaelrog.com](mailto:michael@michaelrog.com)
[slides](http://rog.io/cssconfau16)

* Accelerated Mobile Pages == AMP
* From Google
* Customer dropoff due to load/render times:
 * After 3 seconds, 40% dropoff
 * After 10 seconds, 100% dropoff
* AMP goal of above the fold content load in under 1 second
* Proof of concept
* Mechanisms for caching, pre-rendering and discovery
* AMP comprises of:
 * HTML: Native and custom HTML elements
 * JS: Script library
 * Cache: Prerendering etc

* AMP JS: 
 * async everywhere, DNS preconnect, static layout, content prioritisation (above the fold first)
 * No user-authored JS!

* Fixed size ratios, no scrolling elements
 * 50kb stylesheets, simple selectors
 * Full featured tag set

* [Critical CSS](https://www.smashingmagazine.com/2015/08/understanding-critical-css/) tool
* [Fast DOM](https://github.com/wilsonpage/fastdom) tool


### 4: Josh Johnston—At Least 6 Ways to Win with CSS Modules

[twitter](https://twitter.com/joshwnj)
[www](https://github.com/joshwnj)
[slides](https://github.com/joshwnj/6-ways-to-win)

* CSS Modules: 
 * in js: import styles from 'mycss.css'
 * 'styles' is an object that has css values available as properties (e.g. styles.root etc)
 * self-contained/namespaced scope
 * might not have features you'd expect 
 * automatically namespaces classes i.e .globally unique
* 1) dont need to manually namespace your classes
* 2) write real css with less hacks
 * will make you type more
 * can use flowtype or typescript to receive warnings if mappings invalid
* 3) have explicit mapping between CSS and DOM
 * breaks some familiar patterns
 * can't cascade across stylesheets to refine
* 4) embrace immutability
* 5) give JS modules CSS dependencies
* 6) defeat FORC
 * FORC: Fear Of Removing CSS


### 5: Nadieh Bremer—SVGs beyond mere shapes

[twitter](https://twitter.com/NadiehBremer)
[www](http://visualcinnamon.com/)
[slides](https://nbremer.github.io/svgsbeyondmereshapes/)

* d3 gradients
* hexagons for showing clustering of data trends
* other cool stuff thats on her slides


### 6: Barak Chamo—Hey presto, CSS!

[twitter](https://twitter.com/GoFoolhardy)
[www](https://github.com/barakchamo)

* [CSS Houdini](https://github.com/w3c/css-houdini-drafts)
* Extend CSS today using Javascript
* Rather than waiting for new additions to CSS standard to be proposed, implemented and available to a large proportion of users


### 7: José M. Pérez—Progressive image rendering

[twitter](https://twitter.com/jmperezperez)
[www](https://jmperezperez.com/)
[slides](https://jmperezperez.com/cssconfau16/)

* Works at Spotify
* Keeping markup in sync with selected image is problematic when using srcset
* Lazy loading: check if images are in viewport, or close to, before requesting
 * IntersectionObserver
* What to show when image is loading?
 * Blank, placeholder, background color 
 * Blurred image, fade in real image (Medium does this)
* [canny edge detector example](http://www.polygon.com/a/ps4-review)
 * [Drawing images using edge detection and SVG animation](https://jmperezperez.com/drawing-edges-svg/) 


### 8: Serena Chen—The Ideal Styling Language: a gedankenexperiment

[twitter](https://twitter.com/sereeena)
[www](http://serena.nz/)

* Thought experiment on what an ideal styling language would look like
* [Atomic CSS](https://acss.io/)


### 9: Petra Gulicher—Building a style guide for all Australians

[twitter](https://twitter.com/petronbot)
[www](https://github.com/petronbot)
[blog](http://blog.petragulicher.com/)

* From UsTwo
 * Who made Monument Valley!
* Service standards 
 * [DTA Digital Service Standard](https://www.dta.gov.au/standard/)
 * [UK.Gov Digital Service Standard](https://www.gov.uk/service-manual/service-standard)
 * [DTO Design Guide](http://dto-design-guide.apps.staging.digital.gov.au/)
* People use web browsers on devices you wouldn't expect e.g. Wii
* [https://github.com/AusDTO](https://github.com/AusDTO)