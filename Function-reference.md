##tp_breadcrumbs

`tp_breadcrumbs( separator, menu )` 

Shows the breadcrumbs. 

+ Separator (string) - Sets the character between the page titles. Default `’>’`.
+ Menu (string) - Sets the menu which will be used. Default `mainnav`.

###tp_the_excerpt

`tp_the_excerpt( length, more, content )` 

This function builds a custom excerpt and is located within the parent theme.

+ Length (number) - Sets the number of words used within the excerpt. Default is ’55’ words.
+ More (string) - Sets the custom character(s) after the excerpt. Default is an `&hellip;`.
+ Content (string) - Sets the custom content which you might want to use. Default is empty and uses the regular content.

###tp_pagination

This function builds an pagination for archive pages. 

`tp_pagination(page, pages, range, gap, anchor, before, after, title, nextpage, previouspage, echo)`

+ Page - 
+ Pages - 
+ Range - 
+ Gap - 
+ Anchor - 
+ Before - 
+ After - 
+ Title (string) - Sets the title for the navigation. Default `__( ‘Pagination’, ‘tp’ )`
+ Nextpage (string) - Sets the title for the next page link. Default `__( ‘Next’, ‘tp’ )`
+ Previouspage (string) - Sets the title for the previous page link. Default `__( ‘Previous’, ‘tp’ )`
+ Echo - 