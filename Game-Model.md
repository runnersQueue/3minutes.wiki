# Game Model
[Class Diagram]( https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/CC_XClassDiagram1.png) 
![Class Diagram](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/CC_XClassDiagram1.png?raw=true)

## World
* type: 
This lists the type of World Object (Setting, Enemy, or Main Character).
* Position: 
This lists the current Vector3 position of the object.
* ID: 
This lists the objects unique int identifier.
* IsDead: 
This a Boolean value that reports if World Object is dead (always returns false for Setting objects).
* Damage:
This is an integer value of damage can inflict (always 101 for Setting object).
* Health: 
This returns the int health of the World object (Full is 100. Always 101 for Setting object.)
* UpdatePos():
This method receives a Vector3 and updates World Object Position to those coordinates
* DetectCollision():
This method returns true if another World object is within 0.05 of an object in the X and Y planes. If that other world object inflicts damage, it will automatically reduce Health accordingly.

## MainCharacter
* PositionSinceLastCollide:
This property stores the Vector3 position of the last collision. This is used by DetectCollision to prevent main character from dying immediately (because OnUpdate in view will report a collision several times before main character can move).
* UpdatePos():
This method implements UpdatePos in World.
* DetectCollision():
This method implements DetectCollision in World.
* ReceiveDamage():
This method will decrease health when main character encounters terrain obstacles (aka not enemies—that’s handled by DetectCollision).       
* IsMainCharDead():
This method returns IsDead (Boolean true/false).
* Serialize():
This method provides serialize functionality for the MainCharacter class.
* DeSerialize():
This method provides deserialize functionality for the MainCharacter class.

## Setting

* The Setting() constructor takes a SettingType and Vector3 variable as parameters. The SettingType is passed to type, and the IsDead property is set to false.

* UpdatePos() takes a Vector3 position as a parameter. When implemented, it will change the position of an item in the world

* DetectColllision() takes a dictionary of IDs and WorldObjects as a parameter. When implemented, it will check to see if two objects have collided and animate them accordingly.

* Serialize() and DeSerialize() methods are included in this class. When implemented, Serialize() will deal with the setting and ID of the WorldObject.


## Enemies
* Enemies(): 
instantiates `type` and `IsDead` 
* Serialize(): 
contains the logic to serialize the Enemies class.
* DeSerialize(): 
contains the logic to deserialize the Enemies class. 
* DetectCollision(): 
Detects if the a type `enemies` collides with another object. Returns true is there is a collision. 

## Serializer

* The Serialize():
converts each attribute of the object they represent into their string equivalent, and places these values into a single comma-delimited string. Serialize() is called by the Save() method later.
* The DeSerialize():
takes a single comma-delimited string for a parameter, splits the string on the commas into a string array, arranges/reformats the values of each element of the array according to their original form, and sets the values for each object's properties. DeSerialize() is called by the Load() method later.


## HighScore
* data: 
an instance variable that contains the list of high scores.
* WriteToFile(): 
writes to the file to saving the current list of high scores.
* ReadFromFile(): 
Loads into `data` the contents of the high scores file.
* AddHighScore(): 
Takes in a new score and checks if it belongs in the high scores.  If it does, the new score is added in the proper location in the list and the last item is deleted. 
* GetHighScores(): 
Returns a list of all of the high scores.


## GameController


### Instance Variables

* Difficulty is an enumeration that presents the difficulty options of the game (Easy, Medium, Hard)
* Level is an enumeration that determines which stage will be rendered (One, Two, Three)
* WorldCollection is a Dictionary of IDs and WorldObjects that will contain all the WorldObjects created
* MainChar is a GameController instance of the MainCharacter class.
* Difficulty Selected is a property that returns the difficulty selected by the user.
* HighestLevelReached will determine which of the levels will render. It defaults to One.
* MainCharName is a string variable that will contain the input of the players name.


### Methods

* GameController() is a constructor. It takes a Difficulty parameter to determine the difficulty of the loaded game.

* SetUpLevel<X>() is a trio of methods that will load level one, two, or three, depending on HighestLevelReached. Each will take a difficulty parameter to determine the difficulty logic within each level.

* SetUpLevel() takes a Level and Difficulty parameter. When implemented, it will populate the world with enemies and obstacles respective to each level.

* Load() takes a string parameter of a global file path. When implemented, it will read the file at this location and distribute its columns into a list. Then each element will be deserialized according to its respective version of Serialize() or DeSerialize().

* Save() takes a string parameter of a global file path. When implemented it will serialize the attributes of each object and append the result to a temporary variable. Then, the contents of this variable will be written to the file at the provided location.


## IObserver
* Will allow the Model to interact with the View without violating Model-View Separation. 