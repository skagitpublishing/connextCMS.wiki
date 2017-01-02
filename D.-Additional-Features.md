In addition to the core features like pages, posts, file and image handling, etc., ConnextCMS has some additional features to help website designers who are building specific types of sites like membership sites, ecommerce stores, etc. This page explains each feature, how to use it, and how to configure it.

## Front End Widgets
The feature has been integrated into the ConnextCMS core. Front end widgets are used when website have content that don't fit into the standard Page and Post format. They allows development of content 'chunks' that can be placed anywhere, but updated easily by the end user. 

Each widget contains an array of HTML content, an array of images, and an array of of links. The end user can easily edit the content stored in these arrays using the ConnextCMS dashboard. Each widget is assigned a GUID that is listed next to it in the ConnextCMS dashboard. The widget can then be retrieved on the front end using JavaScript and this GUID. Here is a front end code example for retrieving a widget and displaying the data inside of it:

```
<script type="text/javascript">
  $(document).ready(function() {
      
    $.get('/api/frontendwidget/list', '', function(data) {
        
      try {
        for(var i=0; i < data.frontendwidget.length; i++) {
          var thisWidget = data.frontendwidget[i];

            //Update content with data from the widget
            if(thisWidget._id == "585012b5781d4817fcbb812f") {
              $('#content1').find('.contentTitle').html(thisWidget.contentArray[0]);
              $('#content1').find('.contentBody').html(thisWidget.contentArray[1]);
            }
        }
      } catch(err) {
        ...
      }
    });
  });
</script>
```

## Private Pages
* Explain how to retrieve the GUID for a Page Section and use it to set up a Private Page section that is only accessible to logged in users.

## Modals
* Leverage's Bootstrap's Modal feature. The Modal View library contains useful pre-designed modals for displaying common messages like *waiting*, *success*, or *error* messages.

## Permissions and Securing the API
* CSRF library is in flux
* superuser, admin, user, non-user

## Plugins
* Point to the template I've developed. Allows developers to create their own plugins for ConnextCMS with isolated code paths.

## User Management
* This will be released as a plugin. Allows users to change their profile picture, password, and other user info.
