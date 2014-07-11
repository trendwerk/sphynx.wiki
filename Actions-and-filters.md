##Actions and filters

###tp_enqueue_scripts

This function enqueues scripts that get registered within the parent theme and is located in  `functions.php `.

It also enqueues custom JavaScript files `functions.js`, `responsive.js` and the main Less file `style.less`. We also de-register the default jQuery and add a CDN version, which is likely to already exist within the cache of the user.

###tp_admin_enqueue_scripts

Is also located in  `functions.php ` and enqueues TrendPress scripts used back-end.

###tp_register_sidebars

`tp_register_sidebar()` can be located in `assets/inc/sidebars.php` and registers four sidebars used within the child theme. Widgets in the footer sidebar get a `threecol` class for styling purposes. See [Function Reference/register sidebar](http://codex.wordpress.org/Function_Reference/register_sidebar) for more information.

###tp_register_post_types 

`tp_register_post_types()` can be found in `assets/inc/post-types.php` and adds theme support for post thumbnails and removes support for thumbnails on the pages. 

This is also the place where you want to add your custom image sizes.

###tp_add_editor_styles

`tp_add_editor_styles` lets you build custom styles for your WYSWYG editor, which are automatically included. Use an array to define the title, selector type and class. See [Function Reference/add editor style](http://codex.wordpress.org/Function_Reference/add_editor_style) for more information.

###tp_set_image_sizes
Updates the sizes of basic WordPress image sizes (thumbnail, medium and large).

###tp_modify_profile
Removes AIM, YIM and Jabber and adds Facebook, LinkedIn, Google Plus and Twitter on author profile pages.
