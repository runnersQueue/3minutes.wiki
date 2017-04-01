# Game Model
![Class Diagram]( https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/CC_XClassDiagram1.png?raw=true) 
![Class Diagram](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/CC_XClassDiagram1.png?raw=true)

## World
## MainCharacter
## Setting
## Enemies
## Serializer

The Serialize() method:

    * converts each attribute of the object they represent into their string equivalent, and

    * places these values into a single comma-delimited string.

Serialize() is called by the Save() method later.

The DeSerialize() method:

    * takes a single comma-delimited string for a parameter,

    * splits the string on the commas into a string array,

    * arranges/reformats the values of each element of the array according to their original form, and

    * sets the values for each object's properties.

DeSerialize() is called by the Load() method later.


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
## IObserver