# Serialization Design
by Carlos Santana

## Overview

For my serialization logic, I created an interface called "Serializer". It contains two unimplemented methods: 'Serialize' and 'Deserialize'. The interface is then implemented by the "MainCharacter", "Nature", and "Enemy" classes.


## Logic

The serializers, in general, will convert each attribute of the object they represent into their string equivalent. It will then place these values into a single comma-delimited string.

The deserializers take a single comma-delimited string for a parameter and split the string on the commas into a string array. Then the values of each element of the array are arranged/reformatted according to their original form, after which these values are set for each object's properties.

The Save() method uses the System.IO library. It takes a string parameter containing the desired destination for the save data file. First, a new instance of the StringBuilder() method is put into a temporary variable. Then, the current world's attributes (MainCharacter, Nature, and Enemy) are serialized and appended to the temporary variable. Finally, the contents of the StringBuilder() are written to a new file at the location specified by the filepath parameter.

The Load() method takes a string containing the filepath of the save data file. First, the System.IO will read all of the lines in the provided file into an array of strings, where each element is one line in the array (and therefore, one object's attributes). Then, each element of the array is deserialized in the appropriate object.


## Documents Containing Serialization Logic
The interface is located at [Serializer.cs](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/Model/Serializer.cs)

Serialization/Deserialization can be found at [MainCharacter.cs](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/Model/MainCharacter.cs), [Enemies.cs](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/Model/Enemy.cs), and [Setting.cs](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/Model/Nature.cs).

Load/Save methods can be found in [GameController.cs](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/Model/GameController.cs).

Unit tests for the Serialization and Load/Save Mechanisms can be found in [SerializationTest.cs](https://github.com/runnersQueue/3minutes/blob/master/CC-X/CC-X/Model/SerializationTest.cs).