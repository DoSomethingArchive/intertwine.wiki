Intertwine
-------

### SYNOPSIS

Intertwine is a modification of [Twine.js](https://bitbucket.org/klembot/twinejs), 
the wonderful interactive fiction game creation tool created by Chris Klimas, Leon 
Arnott, Daithi O Crualaoich, Ingrid Cheung, Thomas Michael Edwards, Micah Fitch, 
Juhana Leinonen, and Ross Smith. Many thanks to all of them!

### INSTALLATION

Run `npm install` at the top level of the directory to install all goodies.

You need [Grunt](http://gruntjs.com) to continue. Run `npm install -g grunt-cli`
(you need to have root privileges to achieve this task)

### BUILDING

Run `grunt` to perform a basic build, including creating documentation in doc/;
`grunt watch` will perform the same tasks whenever you make changes to the
source code. `grunt release` will minify everything to as few files as possible
into dist/.

### TESTING

This uses [Selenium IDE](http://docs.seleniumhq.org/projects/ide/) for
automated browser testing. Unfortunately, Selenium IDE does not like running on
the file:// protocol because of JavaScript security restrictions. To facilitate
testing, run `grunt server`, which will spin up a basic web server on port
8000.

### CREATING A GAME

### SAVING A GAME

When you've created a game in your browser, that game is stored in the local memory of your personal machine, **NOT** in cloud storage accessible across machines or browsers. 

This means that in order to create an Intertwine game on one machine and edit it on another, it's important to first publish the story as an HTML file on one machine, save it, and import that HTML file on the machine you'd like to edit it on. 

![How to export (publish) an Intertwine file. ](http://i34.photobucket.com/albums/d147/Tong_Xiang/Screenshot%202015-03-30%2017.04.19_zpsib4yx1af.png "How to export (publish to HTML) an Intertwine file.")

### IMPORTING A GAME
On the home page, click *Import From File* button the the right side of the screen. Choose an HTML intertwine file--for instance, one that you just exported and saved to your machine, and then import it. 

![How to import an Intertwine file.](http://i34.photobucket.com/albums/d147/Tong_Xiang/Screenshot%202015-03-31%2010.22.12_zpsosukiepi.png)

### PLAYING THROUGH A GAME

##Setting up passages
1. The last character in each passage’s “name” or “key” is the response the user provides in order to get to that passage. For instance, a user texts “B” at “L10” in order to get to a passage named "L1B", and texts "A" at "L1B" to arrive at "L1BA". 

##Exporting