`tp_the_excerpt( $length, $more, $content )` 

This function builds a custom excerpt and is located within the parent theme.

+ Length (number) - Sets the number of words used within the excerpt. Default is ’55’ words.
+ More (string) - Sets the custom character(s) after the excerpt. Default is an `&hellip;`.
+ Content (string) - Sets the custom content which you might want to use. Default is empty and uses the regular content.

`tp_pagination( $args )`
This function builds an pagination for archive pages. 

+ **$args** Passes these arguments directly to [paginate_links](http://developer.wordpress.org/reference/functions/paginate_links/).