There are a lot of JavaScript files in a lot of different locations that do a lot of different things. This page maps out the file structure that you'll need to know in order to customize ConnextCMS for you own use. You can also [watch this video](https://www.youtube.com/watch?v=zfti8mfH0x8) that shows how to customize the Content Management System.

The explanations of the file structure below focuses on the `myCMS` directory which contains the files merged from the `keystone4` directory and `connextCMS` directory.

## KeystoneJS File Structure
Below is a modified version of the file layout structure depicted in the [KeystoneJS Getting Started Guide](http://keystonejs.com/docs/getting-started/):

    |--models
    |  Your application's database models
    |--public
    |  Static files (css, js, images, etc.) that are publicly available`
    |--routes
    |  |--api
    |  |  Your application's api controllers
    |  |--views
    |  |  Your application's view controllers
    |  |--index.js
    |  |  Initialises your application's routes and views
    |  |--middleware.js
    |  |  Custom middleware for your routes
    |--templates
    |  |--views
    |  |  Your application's view templates
    |--updates
    |  Data population and migration scripts
    |--package.json
    |  Project configuration for npm
    |--keystone.js
    |  Main script that starts your application

## ConnextCMS File Structure
The KeystoneJS file system above is heavily modified to support new models and API routes. The `models` directory contains all of the same default models that come with KeystoneJS. It also includes several new models like FileUploads.js, ImageUploads.js, Page.js, and PageSection.js. The `routes/index.js` file has also been heavily modified to open up API access to these models. The API interface for each individual model is stored in `routes/api`.

Because ConnextCMS is a **front end** [Backbone.js](http://backbonejs.org/) application, it also contains an extensive file structure independent of KeystoneJS. The files below make up the ConnextCMS back end. You'll find the files controlling this part of the application as follows:

    |--public
    |  |--js
    |  |  |--cms_common.js
    |  |  |  The primary require.js file that is called when the templates/views/dashboard.hbs view is loaded
    |  |  |--lib
    |  |  |  JavaScript library of files called by Require.js and used by ConnextCMS.
    |  |  |--app
    |  |  |  |--main_dashboard_app.js
    |  |  |  |  The main application file that gets loaded and executed first. All other files are loaded after this one.
    |  |  |  |--model
    |  |  |  |  The Backbone.js models.
    |  |  |  |--templates
    |  |  |  |  The HTML templates that gets loaded by each Backbone.js view.
    |  |  |  |--views
    |  |  |  |  The JavaScript files that make up the Backbone.js views.
    |  |  |  |--controller
    |  |  |  |  Not implemented yet. This is directory may be deleted.


## How to Customize the Home Page
* As shown in [this video](https://www.youtube.com/watch?v=zfti8mfH0x8), the primary file that controls the home page is `/myCMS/templates/views/index.hbs`. Although the the extension of this file is '.hbs' you can treat it like an HTML file. .hbs is the extension for a [Handlebars template](http://handlebarsjs.com/). 

* There is also the `/myCMS/templates/views/layouts/default.hbs` that wraps all other .hbs files (including index.hbs). This file controls the main navigation bar and contains the JavaScript that generates the dynamic loading of Sections and Pages.