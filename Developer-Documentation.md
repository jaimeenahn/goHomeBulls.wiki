Our project name is goHomeBulls which is the game that push the bulls to specific destinations. We have a man(user's character) and the man would push the bulls to the targets. So far, the game character can move wherever in the maps we created with pushing bulls. We also have some destinations within the maps. When bulls get the destination, the image of bulls will be changed. 

Most of our variable names are obvious, in other words, you can understand easily by their names.
The thing you might know about this is variables on maps.js which are represented by numbers(MAP_CODE) instead of names.
Fortunately, it is clearly written on maps.js about MAP_CODE.

Our program consists of 

* scene(folder) : Editing for maps(not for alpha version, should be done later)
* game.js : Initial the game
* man.js : Contain mans function going up, down, left, and right
* maps.js : Create map object(stage)
* utils.js : Serialize object and make the game start and reset
* scene_factory.js : Scene constructor
* main.js : Put images to map and running the gate
* stamina.js : Maintain stamina and decrease it by time
* goHomeBulls.html : combine the js files to html.

