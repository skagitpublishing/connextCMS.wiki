There are a lot of JavaScript files in a lot of different locations that do a lot of different things. This page maps out the file structure that you'll need to know in order to customize ConnextCMS for you own use. You can also [watch this video](https://www.youtube.com/watch?v=zfti8mfH0x8) that shows how to customize the Content Management System.

## KeystoneJS File Structure
As per the [KeystoneJS Getting Started Guide](http://keystonejs.com/docs/getting-started/), the KeystoneJS file structure is mapped out as follows:

    |--lib
    |  Custom libraries and other code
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
    |  |--includes
    |  |  Common .jade includes go in here
    |  |--layouts
    |  |  Base .jade layouts go in here
    |  |--mixins
    |  |  Common .jade mixins go in here
    |  |--views
    |  |  Your application's view templates
    |--updates
    |  Data population and migration scripts
    |--package.json
    |  Project configuration for npm
    |--web.js
    |  Main script that starts your application

## ConnextCMS File Structure


## How to Customize the Home Page