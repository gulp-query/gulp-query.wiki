### Example
Install `gulp-query` and plugins
```
npm install gulp-query gulp-query-scss gulp-query-webpack gulp-query-compress
```

`gulp-query-scss` — to compile SCSS
`gulp-query-webpack` — for bundle with CSS, SCSS

Paste the code into your `gulpfile.js` and configure it
```javascript
let build = require('gulp-query')
  , scss = require('gulp-query-scss')
  , compress = require('gulp-query-compress')
  , webpack = require('gulp-query-webpack');

build((query) => {
    // query.plugins([scss, webpack, compress])
    query.plugins(scss, webpack, compress)
      .scss('src/scss/admin.scss','css/undercover.css')
      .scss('src/scss/app.scss','css/','app')
      .webpack('src/js/app.js','js/','app')
      .compress('src/icons/*.png','images/')
      ;
});
```
And feel the freedom
```
gulp
gulp --production // For production (minification)
gulp watch // Watching change
gulp scss // Only for scss
gulp scss:app // Only for app.scss
gulp webpack:app watch // Watching change only for app.js nad app/**/*.js
gulp webpack --production // Production only for webpack
gulp webpack scss
gulp webpack:app compress
...
```
Your results in a clear table

![alt text](console.png "Results")

Easy, right?
* Install the plugins that we use
* Compile the Sass file, `./src/scss/app.sass` to `./css/app.css` and `./src/scss/admin.sass` to `./css/undercover.css`
* Bundle all JavaScript (and any required modules) at `./src/js/app.js` to `./js/app.js`
* Compress images at `./src/icons/*.png` to `images/`
* We can run each task separately

And it's just several lines of code. In contrast to the original... 