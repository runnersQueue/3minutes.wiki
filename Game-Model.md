# Game Model
![Class Diagram](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/CC_XClassDiagram1.png?raw=true)

## World
## MainCharacter
## Setting
## Enemies
## Serializer

    * The Serialize() method will convert each attribute of the object they represent (Enemy, Character, or Setting) into their string equivalent and place these values into a single comma-delimited string, to be used by the Save() method later.

    * The DeSerialize() method takes a single comma-delimited string for a parameter and splits the string on the commas into a string array. Then it arranges/reformats the values of each element of the array according to their original form, after which these values are set for each object's properties.


## HighScore
## GameController
## IObserver