##tp_breadcrumbs

`tp_breadcrumbs( $separator, $menu )` 

Shows the breadcrumbs. 

+ Separator (string) - Sets the character between the page titles. Default `’>’`.
+ Menu (string) - Sets the menu which will be used. Default `mainnav`.

###tp_the_excerpt

`tp_the_excerpt( $length, $more, $content )` 

This function builds a custom excerpt and is located within the parent theme.

+ Length (number) - Sets the number of words used within the excerpt. Default is ’55’ words.
+ More (string) - Sets the custom character(s) after the excerpt. Default is an `&hellip;`.
+ Content (string) - Sets the custom content which you might want to use. Default is empty and uses the regular content.

###tp_pagination

This function builds an pagination for archive pages. 

`tp_pagination( $args )`
+ **$args** Passes these arguments directly to [paginate_links](http://developer.wordpress.org/reference/functions/paginate_links/).