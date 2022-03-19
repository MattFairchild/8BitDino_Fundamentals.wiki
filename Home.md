Welcome to the 8BitDino_Fundamentals wiki!


8BitDino Fundamentals serves as a base for other VR projects.
It includes a number of base functionalities for both Editor and Runtime.

Some of the features are:
RUNTIME:
- a player character to be used in the scene, which includes
  -> hand and head tracking
  -> teleport
- base classes for quickly creating objects which can be interacted with (when using the included player object)
  -> "interactable" class, which gives the option to react to a number of different events
  -> "grababble" , which is a child class of interactable with existing logic already for simply grabbing and releasing the object
  
  
  
Editor:
- verification logic that makes sure certain editor properties exist, such as layers and tags
- editor window to easily add layer/tag verification to automatic scene verification