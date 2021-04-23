Welcome to the alsp.net.api wiki!

1. How to importa a new model with the alps.net.api: 

 > 1. Create a new empty object of the OWLGraph class. This is the control class of the api. (Step 1. in the Picture)
 > 2. Create a string list which contains the paths to all the owl files which should be passed (including the standard pass ont!). (Step 2. in the Picture)
 > 3. Now use the load(List<string> filepaths,  bool boolTree = true) method of the OWLGraph class where you use the already created list for the filepaths as an input (Annotation: The boolean boolTree just switches the creation of the inheritans tree on and off. Because it has a default value, this parameter can usually be ignored). (Step 3. in the Picture)
 > 4. Now the load(List<string> filepaths,  bool boolTree = true) method returns a list containing all the newly created pass process models. Those can be saved in a new list as seen in the picture. (Step 4. in the Picture)

> ![](https://github.com/NicoBaumann454/alsp.net.api/blob/master/creatingModels.PNG)

2. How to export a model with the alps.net.api:

> 1. Create the name given to the exported file (recommended would be to give the file the same name as the ID of the model which should be exported but conform to the file naming scheme of Windows)
> 2. Use the exportModell(PassProcessModel model, string filename) of the OWLGraph class (an instance has to already be created) and give the model which should be exported as the first parameter and the filename of the newly created file as the second. 



