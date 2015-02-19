All these mixins are located in [`assets/sass/_mixins.scss`](https://github.com/trendwerk/trendpress/blob/master/assets/sass/_mixins.scss).

### Animations

```
@mixin animate-this ( $what: all, $time: 0.5s, $ease: ease-in-out )
```

Lets you animate elements with CSS animations. 

+ **$what** Choose which properties you want to animate. Default: ‘All’
+ **$time** Sets the speed of the animation in seconds. Default ‘0.5s’
+ **$ease** Sets the easing of the animation. Default ‘ease-in-out’

### Border radius

```
@mixin border-radius ( $radius )
```

Sets the allround border-radius of an element with vendor pre-fixes.

+ **$radius** Specifies the border-radius size. Default: empty

### Border radiuses

```
@include border-radiuses ( 5px, 5px, 0, 5px )
```

Sets the  border-radius of an element with vendor pre-fixes on all the corners from top right to top left. 

+ **$topright** Top right border-radius .Default: empty
+ **$bottomright** Bottom right border-radius .Default: empty
+ **$bottomleft** Bottom left border-radius. Default: empty
+ **$topleft** Top left border-radius. Default: empty

### Border box

```
@mixin border-box
```

Add the CSS property `box-sizing: border-box` with vendor prefixes to an element of your choice.

### Box shadow

```
@mixin box-shadow ( $shadow )
```

Adds an box shadow to a given element.

+ **$shadow** The shadow

### Columns

```
@mixin columns ( $number, $gap )
```

Set a number of columns and a gap on any given element. First specify the number of columns, then specify the gap between them.

+ **$number** Number of columns
+ **$gap** Size of the gap between the columns

### Elipsis

```
@mixin elipsis
```

Truncates an element with an hidden overflow and an ellipsis.

### Font Awesome (before)

```
@mixin font-awesome-before ( $glyph )
```

+ **$glyph** Sets the correct icon glyph in unicode. See http://fontawesome.io/icons/ for an overview.

### Font Awesome (after)

```
@mixin font-awesome-after ( $glyph )
```

+ **$glyph** Sets the correct icon glyph in unicode. See http://fontawesome.io/icons/ for an overview.

### Horizontal gradient

```
@mixin horizontal-gradient ( $startColor, $endColor )
```

+ **$startColor** The start colour
+ **$endColor** The end colour


### Vertical gradient

```
@mixin vertical-gradient ( $startColor, $endColor )
```

+ **$startColor** The start colour
+ **$endColor** The end colour


### Placeholder

```
@mixin placeholder ( $out, $on )
```

Sets the placeholder focus and blur colors.

+ **$out** The blur color
+ **$on** The focus color

### User select

```
@mixin user-select-none
```

Turns off all user interactions with an element.

### Sprite

```
@mixin sprite ( $top, $left )
```

Use this for creating sprites. 

This mixin has an Media Query built in for retina devices. Use *assets/img/sprite-x2.png* for the retina ready image and then resize it to *500px x 500px* for a regular version.

+ **$top** - The `background-position` top number
+ **$left** - the `background-position` left number