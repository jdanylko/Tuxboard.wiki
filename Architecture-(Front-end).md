# Front-end

#### TL;DR (summary)
* Utilizes ASP.NET Core ViewComponents
* Uses native JavaScript
* Uses a [native Bootstrap 4.x JavaScript library](https://thednp.github.io/bootstrap.native/)
* The primary JavaScript file is located in wwwroot/scripts/tuxboard.js with a common.js file
* Gulp to minify and bundle the JavaScripts and CSS files.
* SaSS to create modular CSS (minimal since it's essentially a component and leveraged by Bootstrap 4.x)
* The dialogs are static HTML except for the dialog's modal body which is dynamically loaded on activation. 
  It's simply a placeholder and are located at the bottom of the Home/index.cshtml page.
* The example starts in the Views/Home/Index.cshtml file with the tuxbar and tuxboard ViewComponents along with the WidgetDialogFrame and ChangeLayoutFrame partials.



## Tuxboard ViewComponents

Each portion of Tuxboard uses ViewComponents for everything HTML. Depending on the ViewComponent,
each one can cascade down to other related ViewComponents. For example, the Tuxboard ViewComponent calls
the LayoutTemplate and the LayoutTemplate calls multiple WidgetTemplates.

The following components use ViewComponents (located in /ViewComponents):

  - **Tuxboard** - HTML Template for a Tuxboard dashboard.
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

## Native JavaScript

tuxboard.js is broken into segments of code to make it more maintainable.

It's broken into 6 parts:

* **Variables** - named classes and id's across the dashboard.
* **Common Functions** - includes jQuery-ish functions
* **Dashboard behaviors** - drag and drop and click events
* **Service functions** - using the new fetch function for server-calls.
* **Add Widget Dialog functions/behaviors** - click events for adding a widget and interacting with the Add Widget dialog using Bootstrap
* **Change Layout Dialog functions/behaviors** - drag and drop and click events for modifying the dashboard layout.

Depending on your CSS library, whether it's Bootstrap, Foundation, or Skeleton (or 
whatever the weekly flavor is), match the variables at the top of the tuxboard.js to your HTML/CSS.

## Native JavaScript Bootstrap 4.x

Adding jQuery to a project would [add 82k to the project](https://mathiasbynens.be/demo/jquery-size). 
Using native JavaScript along with a native Bootstrap makes it a svelte 20k and this provided 
all of the functionality required for an interactive dashboard.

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

**compilerconfig.js**

    [
      {
        "inputFile": "wwwroot/scss/tuxboard.scss",
        "outputFile": "wwwroot/css/tuxboard.css"
      }
    ]
