1. What you definitly need to do 

> If you want to add your own class, it has to at least inherit of the PASSProcessModelElement class (or any other class within the alps.net.api). The reason for this, is that otherwise all of the import and export methods don't know how to deal with the external classes you created. Further, each class you create needs three methods which are: 

     public override bool createInstance(List<string> attribute, List<string> attributeType)

> and 

     public override void completeObject(ref Dictionary<string,PASSProcessModelElement> allElements,ref List<string> tmp)

> and 

    public override void exporting(bool last, string filename)

> If you want to see an example on how to write each of those classes, you can look at the Fully Specified Subject class. This is one of the main classes which uses nearly all of the functionality of the API

2. The ExternalAccess class

> This class is your access to all the import and export methods of the API. Within this class you can write your own implementation of certain import methods. Within the downloadable code you can see a working implementation for each access method. If you code your implementation the same way everything should work without any problems. 