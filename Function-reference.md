### Debugging

```
dbg( $var );
```
Debugs a variable.

### URL helper

```
tp_maybe_add_http( $url );
```
Convert any string (our should-be URL) to a URL by adding `http://` if necessary.

### Pagination

```
tp_pagination( $args );
```
This function builds an pagination for archive pages. 

+ **$args** Passes these arguments directly to [paginate_links](http://developer.wordpress.org/reference/functions/paginate_links/).