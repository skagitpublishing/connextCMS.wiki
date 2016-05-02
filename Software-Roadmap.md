# Current State
ConnextCMS is currently in 'pre-Alpha' release. The code is still very buggy and is intended only for developers who are experienced with JavaScript programming. 

# Feature Roadmap
The tree below shows the planned features that will be developed in ConnextCMS. Versioning follows the [semantic versioning](http://semver.org/) notation pattern of MAJOR.MINOR.PATCH.

## v0.01.00 (Alpha)
* Core functionality working. All bugs around core functionality fixed. Features include:
 * file upload (See Issue [#7](https://github.com/skagitpublishing/ConnextCMS/issues/7))
 * image upload & resize (See Issue [#10](https://github.com/skagitpublishing/ConnextCMS/issues/10))
 * image and file deletion and updating (See Issues [#3](https://github.com/skagitpublishing/ConnextCMS/issues/3), [#4](https://github.com/skagitpublishing/ConnextCMS/issues/4))
 * image and file TinyMCE plugin
 * Posts & Categories (See Issues [#2](https://github.com/skagitpublishing/ConnextCMS/issues/2), [#9](https://github.com/skagitpublishing/ConnextCMS/issues/9))
 * Pages & Sections (See Issues [#8](https://github.com/skagitpublishing/ConnextCMS/issues/8), [#16](https://github.com/skagitpublishing/ConnextCMS/issues/16))
 * Automatic Navigation menu generated from Pages & Sections
 * General usability (See Issues [#11](https://github.com/skagitpublishing/ConnextCMS/issues/11), [#13](https://github.com/skagitpublishing/ConnextCMS/issues/13))

## v0.10.00 (Beta)
* Intermittent issues with Bootstrap Modals fixed. (See Issues [#12](https://github.com/skagitpublishing/ConnextCMS/issues/12), [#6](https://github.com/skagitpublishing/ConnextCMS/issues/6), [#1](https://github.com/skagitpublishing/ConnextCMS/issues/1)) 
* API calls for write or delete use OAuth credentials (See Issue [#5](https://github.com/skagitpublishing/ConnextCMS/issues/5))
* Login goes directly to ConnextCMS rather than KeystoneJS (See Issue [#14](https://github.com/skagitpublishing/ConnextCMS/issues/14))
* File and image deletion in ConnextCMS also deletes the file from the server rather than just the DB.
* User Management in ConnextCMS
* nodemailer integration
* 'Author' GUIDs are replaced by names in the page and post views.
* Finalize the Dashboard UI
* Add checkbox to indicate weather or not Pages should be opened in a new tab in the Navigation Menu.

## v1.00.00 (Major Release)
* Mobile friendly back end.
* Utilize Backbone router functionality and integrate browser back button/history in navigating around the ConnextCMS back end.
* Have Keystone report the IP address of GET and POST on the command line.
* In-App documentation
* Automated tests

## Major release v2.0 and beyond:
* Themes & Plugin Integration
 * Community input needed to make this the best design.