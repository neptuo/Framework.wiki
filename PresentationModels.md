**PresentationModels** provides abstractions of model definition for various purposes. With presentation models you build UIs that are automatically generated, you can build various persistence mechanisms. Presentation models gives you the abstract of how model definition is created and how this definition is used. 

### Model definition

In heart of presentation models there is model definition. Model definition describes the object, or better to say 'type', is are building on. This definition consists of fields, that are defined in object/type, and metadata. Metadata is simple key value collection of items.

Field definition describes single item of model. This is has name and is of some type and, is in the model definition, contains collection of key-value items called metadata.

```C#

[Description("Edit person")]
public class PersonViewModel
{
    [Label("Name")]
    public string FirstName { get; set; }

    [Label("Surname")]
    public string LastName { get; set; }

    [ValueRange(0, 100)]
    [ToolTip("Set person age in range from 0 to 100.")]
    public int Age { get; set; }
}

```

The example class PersonViewModel shows typical model definition, which comes from `.NET` type and custom attributes. Building scaffolding or runtime UI generation on this is great, but presentation models goes to the next level. Not even lets abstract attributes from metadata, but also abstraction the whole source of model definition. One implementation of model definition, place in `Neptuo.PresentationModels.TypeModels` lets build model definition from class like `PersonViewModel`, the other, placed in `Neptuo.PresentationModels.Serialization.Xml`, lets you build models from XML documents. These XML based models but acts exactly the as models defined from .NET type. These is no need to change anything in UI generation process.

With simple XML storage mechanism, you can build whole system without writing any line of code (so, if need only the CRUD UI without any business logic). This is very extreme scenario, but adding some simple parts of system that are customer specific and has 'no real business value' without programming can useful.

### Getting and setting values

