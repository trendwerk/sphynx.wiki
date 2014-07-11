##Mixins

Note: all these mixing are located in `assets/sass/inc/_mixins.scss`

###Animate this

Lets you animate elements with CSS animations. `@mixin animate-this(@what: all, @time: 0.5s, @ease: ease-in-out)` 

+ What - Choose which properties you want to animate. Default: ‘All’
+ Time - Sets the speed of the animation in seconds. Default ‘0.5s’
+ Ease - Sets the easing of the animation. Default ‘ease-in-out’

###Border-radius

Sets the allround border-radius of an element with vendor pre-fixes. `@mixin border-radius (@radius)`

+ Radius - Specifies the border-radius size. Default: empty.

###Border-radiuses

Sets the  border-radius of an element with vendor pre-fixes on all the corners from top right to top left. `.border-radiuses (@topright, @bottomright, @bottomleft, @topleft)`.
