# grunt-contrib-imagemin

[grunt-contrib-imagemin 원문](https://github.com/gruntjs/grunt-contrib-imagemin)

Minify images

> 전문번역이 아니라 원문과 다소 다를수 있으며, 이해하는데 중점을 두시기 바랍니다.

***


Getting Started
This plugin requires Grunt >=0.4.0

If you haven't used Grunt before, be sure to check out the Getting Started guide, as it explains how to create a Gruntfile as well as install and use Grunt plugins. Once you're familiar with that process, you may install this plugin with this command:

npm install grunt-contrib-imagemin --save-dev
Once the plugin has been installed, it may be enabled inside your Gruntfile with this line of JavaScript:

grunt.loadNpmTasks('grunt-contrib-imagemin');
Imagemin task
Run this task with the grunt imagemin command.

Minify images using imagemin.

Comes bundled with the following optimizers:

gifsicle — Compress GIF images
jpegtran — Compress JPEG images
optipng — Compress PNG images
svgo — Compress SVG images
We recommend using grunt-newer to only process changed files as minifying images can be quite slow.

Options
Options will only apply to the relevant files, so you don't need separate targets for png/jpg.

optimizationLevel (png)
Type: Number
Default: 3

Select optimization level between 0 and 7.

The optimization level 0 enables a set of optimization operations that require minimal effort. There will be no changes to image attributes like bit depth or color type, and no recompression of existing IDAT datastreams. The optimization level 1 enables a single IDAT compression trial. The trial chosen is what. OptiPNG thinks it’s probably the most effective. The optimization levels 2 and higher enable multiple IDAT compression trials; the higher the level, the more trials.

Level and trials:

1 trial
8 trials
16 trials
24 trials
48 trials
120 trials
240 trials
progressive (jpg)
Type: Boolean
Default: true

Lossless conversion to progressive.

interlaced (gif)
Type: Boolean
Default: true

Interlace gif for progressive rendering.

####### svgoPlugins (svg)

Type: array
Default: []

Customize which SVGO plugins to use. More here.

use
Type: Array
Default: null

Additional plugins to use with imagemin.

Example config
You can either map your files statically or dynamically.

var mozjpeg = require('imagemin-mozjpeg');
 
grunt.initConfig({
  imagemin: {                          // Task 
    static: {                          // Target 
      options: {                       // Target options 
        optimizationLevel: 3,
        svgoPlugins: [{ removeViewBox: false }],
        use: [mozjpeg()]
      },
      files: {                         // Dictionary of files 
        'dist/img.png': 'src/img.png', // 'destination': 'source' 
        'dist/img.jpg': 'src/img.jpg',
        'dist/img.gif': 'src/img.gif'
      }
    },
    dynamic: {                         // Another target 
      files: [{
        expand: true,                  // Enable dynamic expansion 
        cwd: 'src/',                   // Src matches are relative to this path 
        src: ['**/*.{png,jpg,gif}'],   // Actual patterns to match 
        dest: 'dist/'                  // Destination path prefix 
      }]
    }
  }
});
 
grunt.loadNpmTasks('grunt-contrib-imagemin');
grunt.registerTask('default', ['imagemin']);

# [Release History](https://www.npmjs.com/package/grunt-contrib-imagemin#release-history)