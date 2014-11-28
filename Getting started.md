## Install TrendPress

1. Download the latest version of TrendPress from [github] (https://github.com/trendwerk/trendpress) or use this [direct download] (https://github.com/trendwerk/trendpress/archive/master.zip) link.
2. Unzip the downloaded zip and move it to the themes folder of your WordPress installation: `wp-content/themes`.
3. Rename the folder to a suitable theme name and edit `style.css` to rename the theme name, description and author.
4. Login to your WordPress install and go to design > themes, and activate the theme you just named.
5. All done! You can now start editing the theme.

## Using Sass, CoffeeScript and Grunt

TrendPress uses [Sass] (http://sass-lang.com) as CSS preprocessor and [CoffeeScript] (http://coffeescript.org) as Javascript preprocessor. You'll need [Grunt](http://www.gruntjs.com) to compile the .sass and .coffee files into .css and .javascript files. Here is a quick starter guide on how to use Grunt:

1. Make sure you've got a working Grunt on your machine and follow the [Getting Started guide](http://gruntjs.com/getting-started). 
Also make sure you have [SASS installed](sass-lang.com/install) on your machine. 
4. Open terminal, navigate to your child theme and type `sudo npm install` to install the Grunt dependencies. Follow this up with `grunt` and you're ready to go.