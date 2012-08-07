# Sweany 

## What is it
Sweany is a performance-orientated and programmer-friendly MVC framework for PHP.
The current downloadable version comes with a bb-code forum and a contact form, both implemented as plugins.
These are shipped as examples as there is no documentation yet.

## Screenshots
* [Screenshots ](https://github.com/lockdoc/sweany/wiki/Screenshots)

## Requirements
at least PHP 5.3.0

## Features
* Pages (Model, View Controller based)
* Blocks (Model, View Controller based)
* Layouts (Model, View Controller based)
* Tables (map the database structure)
* Plugins (have Pages, Blocks and Tables)
* Vendors (needs proper testing)
* Helpers (various integrated helper classes)
* Sophisticated HTML Form creation/validation (even automated validation against database entries)
* Supports different languages on the fly (via adding xml files)
* Integrated user management (groups still to come)
* Validator mode
* Syslog (Internal Debug Mode to monitor performance and engine calls)
* Fast core (a single file holds everything to reduce disk loading times... needs to be pushed) 


## Workflow

### Rendering
A view (which represents a single page) renders into a layout, which again renders into the html skeleton.
Views are controlled by the Page MVC structure.
Layouts are controlled by the Layout MVC structure.
Additionally to the above structures, there are also separate blocks, that can render into a view or a layout. Blocks are also controlled by a MVC structure.

### The Page
Currently the url's are named like: http://yourdomain.tld/ControllerName/ControllerFunction/params...
Every public function in a Controller is a Page.
You can also specify a default function that will be called when no function name is present in the url.
Additionally when no controller is specified, the default controller (as stated in the user configuration) is called.
Every controller also has one model, which can have several Tables (the database entities).

### Tables
Every table file matches as table in the sql database. By default, as soon as you have told the table-file which fields are available in the database table, it will have all the default functionality like get, getRow, getField, getFields, count, update, insert, ...
Those functions can of course be overridden in order to have a more specific structure if needed. Such as fetching or inserting from/to two or more tables in one go.

### Model
The model puts it all together and can work on many different tables and pass the needed values on to the controller.

### Blocks and Plugins
Why are they so useful?
Blocks, once created are put into a variable and can be outputted anywhere in the Page view or Layout view. They also accept various parameters (depending on how you program your block) in order to be totally generic.
You could for example build a login box with its complete form and database logic and include it on any page or (more globally) on any layout and depending on the parameter it could also be a logout box.
You could even build the block as a plugin, so that you can use it on many different projects.

Currently sweany ships with a forum plugin, that has a couple of blocks, such as 'myposts' or 'activity overview' which can easily be loaded anywhere needed. The 'myposts' block for example takes a user id as a parameter which and can thus be used to show your own posts or the posts of any user.

Sweany's block concept is similar (but far not yet as powerful) to drupal's block system.

You could even build your project with mostly only blocks and just output them in the view at the desired position. As blocks can also have different views it makes them relatively generic.


### Helpers
Anywhere in the Project (controller, view, model, etc) you have access to them. You can use them for example to alter html elements, such as adding css files, javascript code or forms.
There are also many more others handling sessions, users, etc and soon to be more.

### Languages
Languages are automatically available once you have added the xml file(s). Sweany will then (without you coding anything) assign each pageController's/blockController's/layoutController's function a section in the xml file and you can access the keys via $this->language->xmlkey.
In order to add another language you simply have to add a new xml file.
Switching between languages is already a core functionality. Even the language switcher (flag display) is available via the helpers. You only have to provide an appropriate flag picture.

### Vendors
Will be tested against swiftmailer and various other available plugins soon to finalize the code.
Not yet available in head.


## TODO:
* improve Validator mode
* improve Debugging mode
* improve Fast core
* Vendors need propper testing
* implement CLI core
* write Documentation
* Security testings
* PostgreSQL compatibility 
* favicon.ico, Logo, Artwork and nice CSS Layout
* Need testers and other people willing to contribute code and/or artwork