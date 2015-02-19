### Install TrendPress

1. Download the latest version of TrendPress from [Github] (https://github.com/trendwerk/trendpress) or use this [direct download] (https://github.com/trendwerk/trendpress/archive/master.zip) link.
2. Unzip the downloaded zip and move it to the themes folder of your WordPress installation (`wp-content/themes`).
3. Rename the folder to a suitable theme name and edit `style.css` to rename the theme name, description, author and other information.
4. Login to your WordPress install and go to design > themes, and activate the theme you've just named.
5. All done! You can now start editing the theme.

### Using Sass, CoffeeScript and Grunt

TrendPress uses [Sass] (http://sass-lang.com) as CSS preprocessor and [CoffeeScript] (http://coffeescript.org) as Javascript preprocessor. You'll need [Grunt](http://www.gruntjs.com) to compile the `.sass` and `.coffee` files into `.css` and `.js` files. Here is a quick starter guide on how to use Grunt:

1. You will need to have [Node.js](http://nodejs.org), [Sass](sass-lang.com/install) and [CoffeeScript](http://coffeescript.org) running on your machine in order to start working with Sass and CoffeeScript with Grunt. Then follow the instructions in the Grunt [getting Started guide](http://gruntjs.com/getting-started) to install Grunt.
2. Once you've installed Grunt, open terminal and navigate to the directory where you've installed your theme.
3. Type the command: `sudo npm install` to install the Grunt dependencies.
4. Follow this up with `grunt` and you're ready to start editing your .scss and .coffee files. Grunt wil automatically compile these files into .css and .js files.