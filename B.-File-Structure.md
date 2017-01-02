There are a lot of JavaScript files in a lot of different locations that do a lot of different things. This page maps out the file structure that you'll need to know in order to customize ConnextCMS for you own use. You can also [watch this video](https://www.youtube.com/watch?v=zfti8mfH0x8) that shows how to customize the Content Management System.

The explanations of the file structure below focuses on the `myCMS` directory which contains the files merged from the `keystone4` directory and `connextCMS` directory.

## Droplet File Structure
Weather you [clone the Demo Droplet](https://github.com/skagitpublishing/ConnextCMS/wiki/Installation#cloning-the-live-demo) or [build from source](https://github.com/skagitpublishing/ConnextCMS/wiki/Installation#building-from-source), it is recommended that you follow the same file structure scheme used on the Demo Droplet and described in [this video](https://youtu.be/IrDbdV-t9og). This allows the individual software projects that make up a functional website to each co-exist on their own and be easily combined to make a functional, custom web site or web app.

    |--keystone4
    |  This is where the KeystoneJS files live.
    |  |--node_modules/keystone/
    |  |  Executing `git pull` and `npm install` will update KeystoneJS with the latest code form their 'master' branch.
    |--connextCMS
    |  This is a local copy of the ConnextCMS repo. Execute 'git pull' to get the latest code from the repo.
    |  |--copy-keystone
    |  |  This script file will delete the myCMS directory, then replace it with a copy of the keystone4 directory
    |  |--merge-connextcms-keystone
    |  |  This script file will overwrite the KeystoneJS files in the myCMS directory with files from the ConnextCMS repo, resulting in a working copy of ConnextCMS.
    |--myCMS
    |  This directory contains the working code.
    |  |--keystone.js
    |  |  This is the file you execute to get ConnextCMS up and running with the command `node keystone.js`

Instead of changing the files in the `keystone4` or the `connextCMS` directory directly, the script files in the `connextCMS` directory combine the files into the `myCMS` directory. You then run the ConnextCMS software by executing the command `node keystone.js` in the `myCMS` directory. 

When creating and customizing code for your own website, it is recommended to create a new directory for your own code. You can then create a script file similar to the `merge-connextcms-keystone` script in the `connextCMS` directory to merge your code into the `myCMS` directory. That way all three code repositories (KeystoneJS, ConnextCMS, and your code) can co-exist and are easy to update by executing `git pull` in their respective directories. 

In this scenario, the order of operation (which scripts get run in which order) matters.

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
    |  |  |  JavaScript libraries loaded by Require.js and used by ConnextCMS.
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


