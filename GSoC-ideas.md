# Open Star Tracker
Mentor: [Andrew Tennenbaum](https://github.com/aztennenbaum), [Sam Gawthrop](https://github.com/samgawthrop)

URL: http://github.com/openlunar/openstartracker

* Implement contours method for GPU, or use some other edge detection method available in GPU, for identifying stars in an image
* Implement QUEST filter to smooth attitude output from star tracker
* Improve C/C++ code, rewrite of Python code for memory efficiency
* Develop test to select field-of-view to achieve a desired measurement update frequency

# Starfield Simulator
Mentor: [John Woods](http://github.com/autumnsault)

* Build smartphone based starfield simulator for testing star tracker

# Lunar Renderer
Mentor: [John Woods](http://github.com/autumnsault)

* Build renderer using LRO digital terrain models that draws the moon, with ability to control sun position.
* Renderer should produce high-fidelity images that can be matched to real lunar images using OpenCV descriptors.
* Far-away render during earth–moon transit
* Medium-distance render for low lunar orbit (100km down to 15km)
* Stub out landing renderings for future development?
* C/C++ with Python API

# Flight Software GN&C Library
Mentor: [John Woods](http://github.com/autumnsault), [Sam Gawthrop](https://github.com/samgawthrop)
* Porting some SPICE-like functionalities to simple extractable functions that are optimized for flight software (no dynamic memory, fast, efficient):
** Frame transforms
** Solar ephemeris
** Lunar ephemeris
** Camera frustum intersection with ellipsoid
** Earth magnetic field models

# SpiceyPy: Expose buried functions

Mentor: [Andrew Annex](http://github.com/AndrewAnnex)

URL: https://github.com/AndrewAnnex/SpiceyPy

* SPICE has a lot of functions which aren't documented in the C interface but are nonetheless useful. Examples include the file write utilities and also various geometric functions. We want these exposed to Python in SpiceyPy.
* Handling of SPICE errors is terrible right now. It gives a truncated error message in a lot of cases and it's almost impossible to track down the actual cause of the error without going into the C code. Error handling needs to be refactored.

# Lunar Trajectory
Mentor: [John Woods](http://github.com/autumnsault)

URL: https://github.com/openlunar/trajectory

* There exists a large solution space of lunar trajectories. The library already includes patched conic, and circular restricted three-body problem is in work; we would like to include other strategies as well.

# Open Architecture
Mentors: Morgan Martinez, [Jessy Kate Schingler](https://github.com/jessykate)

* Open source roadmapping and visualization tool that can switch between timeline and network displays, with drill down capability.  
* An open source tool for delegated experts to review and categorize content submissions. 
