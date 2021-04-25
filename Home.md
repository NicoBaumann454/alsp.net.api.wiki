Welcome to the alsp.net.api wiki!

Getting started: 

1. How to import a new model with the alps.net.api: 

 > 1. Create a new empty object of the OWLGraph class. This is the control class of the api. (See Step 1. in Code 1.)
 > 2. Create a string list which contains the paths to all the owl files which should be parsed (including the standard pass ont!). (See Step 2. in Code 1.)
 > 3. Now use the load(List<string> filepaths,  bool boolTree = true) method of the OWLGraph class where you use the already created list for the filepaths as an input (Annotation: The boolean boolTree just switches the creation of the inheritans tree on and off. Because it has a default value, this parameter can usually be ignored). (See Step 3. in Code 1.)
 > 4. Now the load(List<string> filepaths,  bool boolTree = true) method returns a list containing all the newly created pass process models. Those can be saved in a new list as seen in the picture. (See Step 4. in Code 1.)


            //Step 1.
            OwlGraph owlGraph = new OwlGraph();

            //Step 2.
            List<string> path = new List<string>();
            path.Add("D:/Studium KIT/Hiwi IMI KIT/standard_PASS_ont_v_1.0.0.owl");
            path.Add("D:/Studium KIT/Hiwi IMI KIT/abstract-layered-pass-ont.owl");
            path.Add("D:/Studium KIT/Hiwi IMI KIT/2016-06-20_Faller_-_AR-Mockup_Prozess-corrected.owl");

            //Step 3./4.
            List<PassProcessModel> models = owlGraph.load(path);


2. Manipulation of the in-memory model and its elements:

> 1. After importing a new model, you can change each element and each attribute of the elements individually. To do that you can use the getAllElements() method which returns the dictionary with all the elements. 
> 2. Now you can get diffenciate between each element within the dictionary by it's ID (which represents the Key of the Element) or by the object type (Annotation: you can freely change all the elements but you shouldn't change the ID of elements).
> 3. If you now have the element you want to change, each element has set methods for each attribute which are given by the standard pass ontology (Annotation: If you want to add attributes which don't belong to the standart pass ontology, you can use the additionalAttribute and additionalAttributeType lists) 

            //Example oh how to change any object property of any object within the library
            SubjectDataDefinition subjectDataDefinition = new SubjectDataDefinition();

            foreach (FullySpecifiedSubject i in models[0].getAllElements().OfType<FullySpecifiedSubject>())
            {
                i.setDataDefintion(subjectDataDefinition);
            }

3. How to export a model with the alps.net.api:

> 1. Create the name given to the exported file (recommended would be to give the file the same name as the ID of the model which should be exported but conform to the file naming scheme of Windows). (See Step 1. in Code 3.)
> 2. Use the exportModell(PassProcessModel model, string filename) of the OWLGraph class (an instance has to already be created) and give the model which should be exported as the first parameter and the filename of the newly created file as the second. (See Step 2. in Code 3.)

            //Step 0.
            //OwlGraph owlGraph = new OwlGraph();

            //Step 1.
            string filename = models[0].getModelComponentID().Split('#')[1];

            //Step 2. 
            owlGraph.exportModell(models[0], filename);

4. How to create your own in-memory models with the alps.net.api: 

> 1. Use the constructor of the PassProcessModel class and create a new instance of the class. (See Step 1. in Code 4.)
> 2. Now you can create a new layer within the newly created model (Annotation: Even if you don't want to use layers, you have to create at least one). This can be done by using the addLayer(string label) method. (See Step 2. in Code 4.)
> 3. You now can use this layer to create all of the interaction describing components like the fully specified subjects. Exapmles are given underneath Step 3. in Code 4.
> 4. When you create a new fully specified subject, the library will automatically create the behavior of the given subject. Within this behavior you now can create all the behavior describing compontes like a do state etc. (See Step 4. in Code 4.) 
> 5. The last possibility is to delete an element. To do this you can use the delete function which is called like the object type. For an example you can look at Step 5. in Code 4.

            //Step 1.
            PassProcessModel passProcessModel = new PassProcessModel();

            //Step 2.
            passProcessModel.addLayer("defaultLayer");

            //Step 3./4. (with examples of other subjects)
            FullySpecifiedSubject fullySpecifiedSubject1 = passProcessModel.getModelLayer(0).addFullySpecifiedSubject("Subject", "This is a Subject");
            FullySpecifiedSubject fullySpecifiedSubject2 = passProcessModel.getModelLayer(0).addFullySpecifiedSubject("Subject");

            //How to create a multi subject
            MultiSubject multiSubject1 = passProcessModel.getModelLayer(0).addMultiSubject("MultiSubject");

            //How to create a interface subject
            InterfaceSubject interfaceSubject = passProcessModel.getModelLayer(0).addInterfaceSubject("InterfaceSubject", "This is a test interface subject");

            //How to create an Message exchange between two Subjects with a message specification
            passProcessModel.getModelLayer(0).addMessageSpecification("helloWorld", "This will be a test");
            passProcessModel.getModelLayer(0).addMessageExchange("message", "This is a message", 
            passProcessModel.getModelLayer(0).getMessageSpecification(0), fullySpecifiedSubject1, fullySpecifiedSubject2);

            //Step 5. 
            ISendFunction sendFunction = passProcessModel.getModelLayer(0).GetFullySpecifiedSubject(0).getSubjectBehavior().addSendFunction("sendFunction", "Definition");

            passProcessModel.getModelLayer(0).GetFullySpecifiedSubject(0).getSubjectBehavior().deleteSendFunction(sendFunction);
