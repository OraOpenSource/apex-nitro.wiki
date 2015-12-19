For an application to utilize apex-gulp-stack, you will need to add one application process:  

https://github.com/OraOpenSource/apex-gulp-stack/blob/master/script/application_process.sql  

Name: Does not matter. We called it `set_app_images`.  
Process Point (Value Required): `On Load: Before Header`.  

> The application process takes what Gulp has been sending over to G_BROWSERSYNC_HOST and populates a table with the current host. Any device that is accessing the application through that same host will benefit from live changes and synchronization.

The application process above makes use of a single table that can be found here:  
https://github.com/OraOpenSource/apex-gulp-stack/blob/master/script/supporting_objects.sql