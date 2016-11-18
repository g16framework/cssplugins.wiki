 Welcome to the css plugins wiki!

G16 framework is 100% CSS based framework with no single code of javascript. It is lightweight, simple, smart and well structured modular system built upon 16 scalable grids that creates smooth and itch-free responsive layouts. It constructs relevant html elements properties by using only the inline class without writing a single code in your stylesheet.

The system generates clean HTML & CSS modular templates for [typography](http://g16framework.org/components/typography), [grids](http://g16framework.org/components/grid), [form control](http://g16framework.org/components/input-control), [navigation](http://g16framework.org/components/navigation), modal, gallery, accordion and many more features. The system comes with an inbuilt generator such as grid designer and web page flow layout, a reference tool such as test lab that tests the behaviours of all available classes.

## ## ****Features****

*  Over 1500 unique css plugins [plugins](http://g16framework.org/tools/g16reference).
*  100% CSS based code with zero javascript
*  25 different [utility modules](http://g16framework.org/components/) that can be used with any existing design.
*  Responsive and adaptive to all major screen resolutions.
*  A [template ](http://g16framework.org/templates/)base.
*  A code base editor that enables testing of all g16classes.
*  Scalable grid layout system
*  Cross Browser compatibility features with all major modern browsers.

How to use

For single plugins applications, download only the required css plugin and implement it as show below.
The below sample shows the application of badge plugins
~~~
 <link href="badge.css" rel="stylesheet" />
~~~

For multiple requests, call the g16components.css, this file contains all the necessary plugins require to
build website from scratch without writing a single line of code.
Implementation
~~~
 <link href="g16components.css" rel="stylesheet" />
~~~

If the entire g16-library is downloaded instead, the implementation should be done as shown below.
Note: The g16library comprise the 25 css plugins, the fonts class (web-base and google-fonts ), and the icons,
~~~
 <link href="g16library/css/badge.css" rel="stylesheet" />
~~~
~~~
 <link href="g16library/css/components.css" rel="stylesheet" />
~~~