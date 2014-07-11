##Mixins

Note: all these mixing are located in `assets/sass/inc/_mixins.scss`

###Animate this

Lets you animate elements with CSS animations. `@mixin animate-this($what: all, $time: 0.5s, $ease: ease-in-out)` 

+ $what - Choose which properties you want to animate. Default: ‘All’
+ $time - Sets the speed of the animation in seconds. Default ‘0.5s’
+ $ease - Sets the easing of the animation. Default ‘ease-in-out’

For example `@include animate-this(color, 0.75s, ease-in-out);`

###Border-radius

Sets the allround border-radius of an element with vendor pre-fixes. `@mixin border-radius ($radius)`.

+ Radius - Specifies the border-radius size. Default: empty

For example `@include border-radius(5px);`

###Border-radiuses

Sets the  border-radius of an element with vendor pre-fixes on all the corners from top right to top left. `@include border-radiuses(5px, 5px, 0, 5px);`.

+ $topright - Top right border-radius .Default: empty
+ $bottomright - Bottom right border-radius .Default: empty
+ $bottomleft - Bottom left border-radius. Default: empty
+ $topleft - Top left border-radius. Default: empty

For example `@include border-radiuses(5px, 0, 5px, 5px)`

###Border-box

Add the CSS property `box-sizing: border-box` with vendor prefixes to an element of your choice. This mixin has no further options.

###Box-shadow

Adds an box shadow to a given element. `@mixin box-shadow($shadow)`. 

+ $shadow - The shadow

For example: `@include box-shadow(1px 1px 1px rgba(0,0,0,0.5);`

###Columns

Set a number of columns and a gap on any given element. First specify the number of columns, then specify the gap between them.

+ $number - Number of columns
+ $gap - Size of the gap between the columns

For example `@include columns(3, 30px);`

###Elipsis

Truncates an element with an hidden overflow and an ellipsis. This mixin has no further options.

###Font Awesome before/after

These two mixins add an Font Awesome glyph before or after any given element.

+ $glyph - Sets the correct icon glyph in unicode. See http://fontawesome.io/icons/ for an overview.

For example `@include font-awesome-before('\ f0fc');`

Or `@include font-awesome-after('\ f0fc');`

###Horizontal gradient

Makes a nice horizontal gradient. 

+ $startColor - The start colour
+ $endColor - The end colour

For example `@include horizontal-gradient(#000, #333);`

###Placeholder

Sets the placeholder focus and blur colours.

+ $out - The blur color
+ $on - The focus color

For example `@include placeholder(#999, #333);`

###User select

Turns off all user interactions with an element. This mixin has no further options.

###Sprite

Use this for creating sprites. 

+ $top - The `background-position` top number
+ $left - the `background-position` left number

This mixin has an Media Query built in for retina devices. Use *assets/img/sprite-x2.png* for the retina ready image and then resize it to *500px x 500px* for a regular version.

For example `@include sprite(0px, 20px);`

###Vertical gradient*

* See Horizontal gradient