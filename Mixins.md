##Mixins

Note: all these mixing are located in `assets/sass/inc/_mixins.scss`

###Animate this

Lets you animate elements with CSS animations. `@mixin animate-this($what: all, $time: 0.5s, $ease: ease-in-out)` 

+ What - Choose which properties you want to animate. Default: ‘All’
+ Time - Sets the speed of the animation in seconds. Default ‘0.5s’
+ Ease - Sets the easing of the animation. Default ‘ease-in-out’

For example `@include animate-this(color, 0.75s, ease-in-out);

###Border-radius

Sets the allround border-radius of an element with vendor pre-fixes. `@mixin border-radius ($radius)`. For example `@include border-radius(5px);`

+ Radius - Specifies the border-radius size. Default: empty.

###Border-radiuses

Sets the  border-radius of an element with vendor pre-fixes on all the corners from top right to top left. `@include border-radiuses(5px, 5px, 0, 5px);`.

###Border-box

Add the CSS property `box-sizing: border-box` with vendor prefixes to an element of your choice.

###Box-shadow

Adds an box shadow to a given element. `@mixin box-shadow($shadow)`. For example: `@include box-shadow(1px 1px 1px rgba(0,0,0,0.5);`

###Columns

Set a number of columns and a gap on any given element. For example `@include columns(3, 30px);` First specify the number of columns, then specify the gap between them.