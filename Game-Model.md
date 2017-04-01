# Game Model
![Class Diagram](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/CC_XClassDiagram1.png?raw=true)

## World
## MainCharacter
## Setting
## Enemies
## Serializer

The serializers, in general, will convert each attribute of the object they represent into their string equivalent. It will then place these values into a single comma-delimited string.

The deserializers take a single comma-delimited string for a parameter and split the string on the commas into a string array. Then the values of each element of the array are arranged/reformatted according to their original form, after which these values are set for each object's properties.


## HighScore
## GameController
## IObserver