This helper class lets you create the settings page for your plugin using the Wordpress Settings API without having to deal with the API directly.
You follow the steps:
1. copy the class in plugin assets folder and require the class in your plugin files (add dependency)
2. hook into `admin_menu` and provide a callback function
3. Provide the array to build your sections and fields. Its that easy.

Simple Example:
Here is a [simple example code](Simple-Example) that will create:
* Menu
* 2 Sections
* Fields under section

All the fields are sanitized automatically with the option to override sanitize function callback.

Following Fields are Available:
* text
* url
* number
* color
* textarea
* radio
* select
* checkbox
* multicheck
* media
* file
* posts (WP posts and Custom Post Types)
* pages (WP pages)
* password 
* html





