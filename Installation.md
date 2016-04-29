This page describes the two ways of installing ConnextCMS on your own server: 1) Cloning the Demo Droplet or 2) Building from source.

## Cloning the Live Demo
ConnextCMS has been developed for operation on a [Digital Ocean Droplet](https://m.do.co/c/8f47a23b91ce). A fully operational server with both ConnextCMS and KeystoneJS installed has been prepared for those interested in trying out the software. You'll need to create a Digital Ocean account in order to receive a copy of the Droplet. By singing up with [this affiliate link](https://m.do.co/c/8f47a23b91ce), you will recieve a $10 credit to your account. The $5/month Droplet is more than capable of running a website.

* [Create a Digital Ocean Account](https://m.do.co/c/8f47a23b91ce)
* [Request a ConnextCMS Droplet Image](http://connextcms.com/page/clone-your-own)


## Building From Source
Before installing ConnextCMS, you will need an operational copy of KeystoneJS. You can follow the [KeystoneJS Getting Started Guide](http://keystonejs.com/docs/getting-started/) or the instructions on the [KeystoneJS GitHub Page](https://github.com/keystonejs/keystone). 

After you get KeystoneJS running successfully, installing ConnextCMS consists of the following steps. It's assumed that you are running on Ubuntu or similar *nix flavor of operating system:

 1. Clone this repository with the command `git clone https://github.com/skagitpublishing/ConnextCMS`

 2. Rename the directory with the KeystoneJS installation to `keystone4`

 3. Create a new directory called `myCMS`

 4. Execute the two script files in the ConnextCMS directory with the commands `./copy-keystone` and then `./merge-connextcms-keystone`

 5. Change directory into `/myCMS/private/nodemailer-service/`

 6. Run `npm install` to install the nodemailer dependencies

 7. Start nodemailer in the background with `node app.js &`

 8. Change directory to `/myCMS` and start KeystoneJS with `node keystone.js &`