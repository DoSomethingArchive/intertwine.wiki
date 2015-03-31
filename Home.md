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
1. In order to create a game, click on `blank_game_template (sci sleu format)` on the home screen. 
Two notes: 

  * The game has the science sleuth endgame format, where a user receives 2 endgame messages--first, a message based on whether or not the group has solved the mystery (founded on an aggregate of all player choices) and second, a message based on what rank the individual has earned within the group (comparing the individual's number of correct choices to those of other players.) 

  * The game is a blank template. When you open up the game, you'll notice that most of the passages are yellow--this is to signify that an opt-in-path hasn't been entered for that passage yet. 

2. Use the game campaign you've created in Mobile Commons to populate the **Story Configuration** passage card at the top of the page.

3. For each passage card, fill in a few things: 
  
  1. The title of the card. This will be filled out for you already, if you're using the blank science sleuth game template. Note that the syntax, something like "L1AB", signifies "L" for level, "1" for level number, "A" for the first choice the user made in the level to arrive at that passage node, and "B" for the second choice the user made to arrive at that passage node". If passage L1A links to passage L1AB, note that the name L1AB is used in the link written in L1AB to connect them. More on links below. 

  2. The Mobile Commons 

####Setting up passages


The last character in each passage’s “name” or “key” is the response the user provides in order to get to that passage. For instance, a user texts “B” at “L10” in order to get to a passage named "L1B", and texts "A" at "L1B" to arrive at "L1BA". Hence, it's important to make sure that one passage's written links correspond to the name of the passage you want to link it to. (It'll be obvious, though, if a passage isn't connected to anything--there won't be a line coming from it or going to it.) 

2. So 




### SAVING A GAME

When you've created a game in your browser, that game is stored in the local memory of your personal machine, **NOT** in cloud storage accessible across machines or browsers. 

This means that in order to create an Intertwine game on one machine and edit it on another, it's important to first publish the story as an HTML file on one machine, save it, and import that HTML file on the machine you'd like to edit it on. 

![How to export (publish) an Intertwine file. ](http://i34.photobucket.com/albums/d147/Tong_Xiang/Screenshot%202015-03-30%2017.04.19_zpsib4yx1af.png "How to export (publish to HTML) an Intertwine file.")

### IMPORTING A GAME
On the home page, click *Import From File* button the the right side of the screen. Choose an HTML intertwine file--for instance, one that you just exported and saved to your machine, and then import it. 

![How to import an Intertwine file.](http://i34.photobucket.com/albums/d147/Tong_Xiang/Screenshot%202015-03-31%2010.22.12_zpsosukiepi.png)

### PLAYING THROUGH A GAME

####Exporting