# Front-end

#### TL;DR (summary)
* Utilizes ASP.NET Core ViewComponents
* Uses native JavaScript through Bootstrap 5 (alpha 1)
* <strike>Uses a [native Bootstrap 4.x JavaScript library](https://thednp.github.io/bootstrap.native/)</strike>
* The primary TypeScript file is located in wwwroot/src/tuxboard.ts
* Gulp to transpile, minify, and bundle the TypeScript and CSS files.
* SaSS to create modular CSS (minimal since it's essentially a component and leveraged by Bootstrap 5.x)
* The dialogs are static HTML except for the dialog's modal body which is dynamically loaded on activation. 
  It's simply a placeholder and are located at the bottom of the Home/index.cshtml page.
* The example starts in the Views/Home/Index.cshtml file with the tuxbar and tuxboard ViewComponents along with the WidgetDialogFrame and ChangeLayoutFrame partials.
* **Clarification:** This project is meant to be an example of using the server-side Tuxboard.Core library. You can use and enhance the TypeScript in your own projects. If you want to, you could ditch all of this and create an ASP.NET Core WebApi so your Vue/Angular/React application can call dashboard components.



## Tuxboard ViewComponents

Each widget of Tuxboard uses ViewComponents for everything HTML. Depending on the ViewComponent,
each one can cascade down to other related ViewComponents. For example, the Tuxboard ViewComponent calls
the LayoutTemplate and the LayoutTemplate calls multiple WidgetTemplates.

The following components are ViewComponents (located in /ViewComponents):

  - **Tuxboard** - HTML Template for a top-level Tuxboard dashboard.
  - **LayoutTemplate** - HTML Template for the layout of the dashboard (called from Tuxboard ViewComponent)
  - **WidgetTemplate** - HTML Template for each Widget on the dashboard (called from the LayoutTemplate ViewComponent)
  - **WidgetSettings** - HTML Template for a Widget's Settings
  - **Tuxbar** - HTML Template for the Layout and Add Widget button
  - **Widget** - Widget Traffic Cop to load and render the widget's content
  
The core Views (HTML) are located in the /Features/Shared/Components.

Open each Default.cshtml and notice the model passed in to understand what you can use in each ViewComponent.
This gives you the ability to structure any one of the components for specific HTML enhancements to your dashboard.

There is also a WidgetViewComponent. This is used to render the widget's contents located 
in /Widgets/&lt;WidgetName&gt;/Default.cshtml.

## TypeScript

tuxboard.ts is the entry point for the library and uses a hierarchical approach of each module.

It's broken into 6 folders:

* **Core** - Required classes.
* **Extras** - Includes Dialogs and Tuxbar controls
* **Models** - Simple models as classes used from Tuxboard API
* **Services** - JavaScript Fetch calls utilizing a promise-based repository for HTML and API retrieval.
* **Widgets** - Contains the general template for a widget's toolbar, settings, and placement on a Tuxboard.

Depending on your CSS library, whether it's Bootstrap, Foundation, or Skeleton (or 
whatever the weekly flavor is), match the variables at the top of the tuxboard.js to your HTML/CSS.

## Front-end Tools Used.

For building the project, I used Visual Studio 2019 along with:
 * **Gulp** - using the Task Runner Explorer (under View -> Other Windows -> Task Runner Explorer)
 * **[Web Essentials](http://vswebessentials.com/)** - Used with Visual Studio; Can't live without it. 
 * **[Productivity Power Tools (2019)](https://marketplace.visualstudio.com/items?itemName=VisualStudioPlatformTeam.ProductivityPowerPack2017)** - Used with Visual Studio; Also, a great collection of extensions.

## Dialogs

The dialogs used (Add Widget & Change Layout) are included in the Views/Shared folder called ChangeLayoutFrame.cshtml and WidgetDialogFrame.cshtml.
On activating each dialog, they load their respective content into the modal body.

Make sure you include these HTML dialogs if you want the Tuxbar functionality available in your own projects.


## Files

**gulpfile.js**
    
    "use strict";

    var gulp = require("gulp"),
        concat = require("gulp-concat"),
        cssmin = require("gulp-cssmin"),
        htmlmin = require("gulp-htmlmin"),
        uglify = require("gulp-uglify"),
        merge = require("merge-stream"),
        del = require("del"),
        bundleconfig = require("./bundleconfig.json");

    var regex = {
        css: /\.css$/,
        html: /\.(html|htm)$/,
        js: /\.js$/
    };

    gulp.task("min", ["min:js", "min:css", "min:html"]);

    gulp.task("min:js", function () {
        var tasks = getBundles(regex.js).map(function (bundle) {
            return gulp.src(bundle.inputFiles, { base: "." })
                .pipe(concat(bundle.outputFileName))
                .pipe(uglify())
                .pipe(gulp.dest("."));
        });
        return merge(tasks);
    });

    gulp.task("min:css", function () {
        var tasks = getBundles(regex.css).map(function (bundle) {
            return gulp.src(bundle.inputFiles, { base: "." })
                .pipe(concat(bundle.outputFileName))
                .pipe(cssmin())
                .pipe(gulp.dest("."));
        });
        return merge(tasks);
    });

    gulp.task("min:html", function () {
        var tasks = getBundles(regex.html).map(function (bundle) {
            return gulp.src(bundle.inputFiles, { base: "." })
                .pipe(concat(bundle.outputFileName))
                .pipe(htmlmin({ collapseWhitespace: true, minifyCSS: true, minifyJS: true }))
                .pipe(gulp.dest("."));
        });
        return merge(tasks);
    });

    gulp.task("clean", function () {
        var files = bundleconfig.map(function (bundle) {
            return bundle.outputFileName;
        });

        return del(files);
    });

    gulp.task("watch", function () {
        getBundles(regex.js).forEach(function (bundle) {
            gulp.watch(bundle.inputFiles, ["min:js"]);
        });

        getBundles(regex.css).forEach(function (bundle) {
            gulp.watch(bundle.inputFiles, ["min:css"]);
        });

        getBundles(regex.html).forEach(function (bundle) {
            gulp.watch(bundle.inputFiles, ["min:html"]);
        });
    });

    function getBundles(regexPattern) {
        return bundleconfig.filter(function (bundle) {
            return regexPattern.test(bundle.outputFileName);
        });
    }

**bundleconfig.js**

    [
      {
        "outputFileName": "wwwroot/css/tuxboard.min.css",
        "inputFiles": [
          "wwwroot/css/tuxboard.css"
        ],
        "minify": {
          "enabled": true,
          "commentMode": "none"
        }
      }
      ,
      {
        "outputFileName": "wwwroot/js/tuxboard.min.js",
        "inputFiles": [
          "wwwroot/scripts/common.js",
          "wwwroot/scripts/tuxboard.js"
        ],
        "minify": {
          "enabled": true,
          "commentMode": "none"
        }
      }
    ]

