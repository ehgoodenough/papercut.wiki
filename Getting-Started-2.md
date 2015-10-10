# Exploring and Editing #

## Exploring the code ##

If you look around the code, you'll see a directory named ``source``; this is where all the code goes. Look through it! You'll see three files, index.html and index.css and index.js. When the project is built, these are the three files that are compiled.

## Building the code ##

    $ node build

This will build your project. If you open the new ``build`` directory it created, what do you see? You should see the project build for web, osx, and windows. You can open up ``build/web/index.html`` in your browser to see the game. If applicable, you can also open the binary executable in either the ``build/win`` or ``build/osx`` folders.

## Editing ##

    $ node build server

This will run the build process constantly! You'll notice it blocks your terminal; this is because it is still running. If you make a change, it'll rebuild instantly!

Make changes to index.js, and index.html, and index.css. Try to make an error, and see what happens.

But now that you've made a change, how can I share it? Continue to [Contributing and Collaborating](Getting-Started-3) to learn how!