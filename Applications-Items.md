For an application to utilize apex-gulp-stack, you will need to add these two application items:

## G_BROWSERSYNC_HOST
Scope: `Application`  
Session State Protection: `Unrestricted`  
> **G_BROWSERSYNC_HOST** is the link between Gulp and APEX. It is used by Gulp to send the current host (localhost or your local network IP address) to the application.

## G_APP_IMAGES
Scope: `Application`  
Session State Protection: `Restricted - May not be set by the browser`  
> **G_APP_IMAGES** is what replaces #APP_IMAGES#. All your static files (Javascript & CSS) will point to **G_APP_IMAGES**.

Examples:  
&G_APP_IMAGES.dist/js/app#MIN#.js  
&G_APP_IMAGES.dist/css/app#MIN#.css