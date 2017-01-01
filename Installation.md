This page describes the two ways of installing ConnextCMS on your own server: 

1. Cloning the Demo Droplet or 
2. Building from source.

## Cloning the Live Demo
ConnextCMS has been developed for operation on a [Digital Ocean Droplet](https://m.do.co/c/8f47a23b91ce). A fully operational server with both ConnextCMS and KeystoneJS installed has been prepared for those interested in trying out the software. You'll need to create a Digital Ocean account in order to receive a copy of the Droplet. By singing up with [this affiliate link](https://m.do.co/c/8f47a23b91ce), you will recieve a $10 credit to your account. The $5/month Droplet is more than capable of running a website.

* [Create a Digital Ocean Account](https://m.do.co/c/8f47a23b91ce)
* [Request a ConnextCMS Droplet Image](http://connextcms.com/page/clone-your-own)

1. Change directory into the `connextCMS` directory and update the repository by executing `git pull`.

2. Once your clone is up and running, you'll want to update these lines in the file `connextCMS/public/js/app/main_dashboard_app.js` to reflect the IP address of your droplet and the port you'd like to run the application on:

 1. `global.serverIp = "107.170.244.232";`
 2. `global.serverPort = "3000";`

3. Change directory into the `connextCMS` directory. Update the repository, then execute the two scripts with these commands:

 1. `./copy-keystone`
 2. `./merge-connextcms-keystone`

## Installation Best Practice
Weather you start your installation from a clone or build from source, it's best to follow the [Droplet File Structure](https://github.com/skagitpublishing/ConnextCMS/wiki/File-Structure#droplet-file-structure) and keep your software installations and operational website software in separate directories. On the clone, you'll notice that KeystoneJS lives in its own directory `keystone4` and ConnextCMS lives in its own directory `connextCMS`. A third directory, `myCMS` is created by running the `./copy-keystone` and `./merge-connextcms-keystone` scripts in the `connextCMS` directory. These two scripts combine the two software projects.

When creating and customizing your own site, it is best to mimic this setup by creating your own directory. For example, let's call this directory `website`. By copying the various files you need to modify from the `keystone4` and `connextCMS` directory and putting them in the `website` directory, you can keep the (now) three software projects separate. Copy and modify the `./merge-connextcms-keystone` script file to overwrite the files in the `myCMS` directory with your modified files stored in `website`. 

By following this scheme, you'll be able to independently update the ConnextCMS and KeystoneJS software and easily merge those updates into your website. You can also create your own git repository in the `website` directory that only contains your modified code. No need to copy redundant code from ConnextCMS or KeystoneJS.

## Configuring the Superuser Account
When you first log into KeystoneJS on your cloned copy of ConnextCMS using the default user@keystonejs.com/admin login, the system won't be able to identify you yet as a superuser. By default that account only has 'admin' permissions and the system will send you to the ConnextCMS dashboard. 

After the ConnextCMS dashboard comes up, open a developer console in your web browser. Query the `userdata` variable and get the `_id` property. Here is a screenshot illustrating how to pull up a developer console in Chrome and look up this data.

![Superuser config](https://github.com/skagitpublishing/ConnextCMS/blob/unstable/public/images/superuser-config-screenshot.jpg)

Put the GUID assigned to this _id in the file keystone.js. Near the bottom you'll see the code `keystone.set('superusers' [])`. Insert your hash inside that array so that is looks similar to this: `keystone.set('superusers' [58472dda8783bc56570f090f]);`

You can now restart the keystone.js program and the system will identify the `user@keystonejs.com/admin` login as a superuser. Once the system knows the GUID, you can change the name, login, and password and the system will still identify that user account as a superuser. A link in the left menu will appear labeled 'Keystone Admin UI', allowing you to go to the KeystoneJS Admin UI.


## Building From Source
Before installing ConnextCMS, you will need an operational copy of KeystoneJS. You can follow the [KeystoneJS Getting Started Guide](http://keystonejs.com/docs/getting-started/) or the instructions on the [KeystoneJS GitHub Page](https://github.com/keystonejs/keystone). 

After you get KeystoneJS running successfully, installing ConnextCMS consists of the following steps. It's assumed that you are running on Ubuntu or similar *nix flavor of operating system:

 1. Clone this repository with the command `git clone https://github.com/skagitpublishing/ConnextCMS`

 2. Rename the directory with the KeystoneJS installation to `keystone4`

 3. Create a new directory called `myCMS`

 4. Update these lines in the file `connextCMS/public/js/app/main_dashboard_app.js` to reflect the IP address of your droplet and the port you'd like to run the application on:
  1. `global.serverIp = "107.170.244.232";`
  2. `global.serverPort = "3000";`

 5. Execute the two script files in the ConnextCMS directory with the commands `./copy-keystone` and then `./merge-connextcms-keystone`

 6. Change directory into `/myCMS/private/nodemailer-service/`

 7. Run `npm install` to install the nodemailer dependencies

 8. Start nodemailer in the background with `node app.js &`

 9. Change directory to `/myCMS` and start KeystoneJS with `node keystone.js &`


## Customizing Your Installation
The instructions below provide tips for further customizing ConnextCMS to your needs. Not everyone will want to follow the steps below, but many will, depending on their needs.

### How to Customize the Home Page
* As shown in [this video](https://www.youtube.com/watch?v=zfti8mfH0x8), the primary file that controls the home page is `/myCMS/templates/views/index.hbs`. Although the the extension of this file is '.hbs' you can treat it like an HTML file. .hbs is the extension for a [Handlebars template](http://handlebarsjs.com/). 

* There is also the `/myCMS/templates/views/layouts/default.hbs` that wraps all other .hbs files (including index.hbs). This file controls the front end navigation bar and contains the JavaScript that generates the dynamic loading of Sections and Pages in that navigation menu.

### Run on Port 80
Port 80 is the normal http port used to serve webpages. Calling http://ConnextCMS.com is the same thing as calling http://ConnextCMS.com:80. By default KeystoneJS runs on Port 3000. The program will require special permissions within the operating system in order to run on port 80. The instructions below assume you are running the software on a Digital Ocean Droplet running Ubuntu Linux OS.

The instructions below are modified from this [Digital Ocean tutorial on using PM2](https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps).

 1. First, ensure you have a user with sudo privileges. For the purposes of this example, we'll use the default 'demouser' that comes with the [ConnextCMS clone](http://connextcms.com/page/clone-your-own).

 2. Second, install PM2 with the following command `sudo npm install -g pm2`. PM2 will restart your application as a service when the server reboots or if your software crashes.

 3. Give node permission to run applications on port 80 by running the following commands:
  1. `sudo apt-get install libcap2-bin`
  2. `sudo setcap cap_net_bind_service=+ep /usr/bin/nodejs`

 4. Now setup PM2 to run as a startup service by executing this command:
  1. `sudo env PATH=$PATH:/usr/bin pm2 startup -u demouser `

 5. Modify `myCMS/keystone.js` and add the line `'port': 80` to the end of `keystone.init()` to tell KeystoneJS to operate on port 80 instead of port 3000.

 6. Start KeystoneJS with PM2:
  1. `cd ~/myCMS`
  2. `pm2 start keystone.js`

 7. Optionally, start the nodemailer service with `pm2 start private/nodemailer-service/app.js`

 8. Instruct PM2 to run these applications should the server reboot: `pm2 save`


### Setting Up Nodemailer
[Nodemailer](https://nodemailer.com/) is a node.js library that creates a set of commands to interface with a mail server.  The version that comes in the `connextCMS/private/nodemailer-service` directory has been wrapped into an Express.js application to run as a web service on port 3001. By default the service is set up to work with Gmail. All that is required is to open the `/connextCMS/private/nodemailer-service/app.js` file and edit the following lines at the top of the file:

    var gmail_from = 'no.reply.mymailer@gmail.com';
    var gmail_username = 'no.reply.mymailer@gmail.com';
    var gmail_password = 'xxxxxxxx';

You will need to add you the username and password for the gmail account to that file, and you will also need to enable 'Less Secure' apps in the Google account. More details can be found in Nodemailer's [Using Gmail](https://nodemailer.com/using-gmail/) guide.


