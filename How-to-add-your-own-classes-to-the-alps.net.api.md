1. What you definitly need to do 

> If you want to add your own class, it has to at least inherit of the PASSProcessModelElement class (or any other class within the alps.net.api). The reason for this, is that otherwise all of the import and export methods don't know how to deal with the external classes you created. Further, each class you create needs three methods which are: 

     public override bool createInstance(List<string> attribute, List<string> attributeType)

and 

     public override void completeObject(ref Dictionary<string, PASSProcessModelElement> allElements, ref List<string> tmp)

and 

    public override void exporting(bool last, string filename)

If you want to see an example on how to write each of those classes, you can look at the Fully Specified Subject class. This is one of the main classes which uses nearly all of the functionality of the API

2. The ExternalAccess class