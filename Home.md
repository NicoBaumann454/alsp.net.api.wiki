Welcome to the alsp.net.api wiki!

1. How to create a new in-memory model with the alps.net.api: 

 > 1. Create a new empty object of the OWLGraph class. This is the control class of the api.
 > 2. Create a string list which contains the paths to all the owl files which should be passed (including the standard pass ont!)
 > 3. Now use the load(List<string> filepaths,  bool boolTree = true) method of the OWLGraph class where you use the already created list for the filepaths as an input (Annotation: The boolean boolTree just switches the creation of the inheritans tree on and off. Because it has a default value, this parameter can usually be ignored). 
 > 4. Now the load(List<string> filepaths,  bool boolTree = true) method returns a list containing all the newly created pass process models. Those can be saved in a new list as seen in the picture.

