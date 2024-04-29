The `SysML2.NET.CodeGenerator` project contains convention-based [HandleBars.NET](https://github.com/Handlebars-Net/Handlebars.Net) code generators that use the [SysML2 Ecore meta-model](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.ecore) as input for code-generation. The Starion Group [ecorenetto](https://ecorenetto.org/) library is used to parse the [SysML.ecore](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.ecore) model.

> NOTE: The code-generators are executed by running the associated test fixtures of the `SysML2.NET.CodeGenerator.Tests` project.

## Project Structure

The following folders are present in the code generator project:

### Data Model

The SysML2 data model is maintained using UML and is converted to an Ecore model. The source models can be found here [SysML.uml](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.uml) and here [SysML.ecore](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.ecore), the Ecore model is manualy copied from the `Systems-Modeling/SysML-v2-Pilot-Implementation` git repository to the `data model` folder on each monthly release.

### Extensions

The `Extensions` namespace (folder) contains static extension methods to support code generation specific to the SysML.Ecore metamodel. For instance, the `QueryCSharpTypeName` and `QueryGraphQLTypeName` provide (hard-coded) mappings of a Type in the Ecore model to its C# or GraphQL counterpart.

### Generators

The `Generators` namespace (folder) contains all the code generators.

### HandleBarHelpers

The `HandleBarHelpers` namespace (folder) contains the custom [Block Helpers](https://github.com/Handlebars-Net/Handlebars.Net) that are used by the codegenerators. Block helpers make it possible to define functionality that can invoke the passed block with a new context.

### Inspector

The [ModelInspector](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Inspector/ModelInspector.cs) class is used to perform a variability  analysis of the SysML.Ecore model to investigate and report on all the variations in data-types, multiplicity, inheritance etc. that are presented in the datamodel

### Templates

 The generator templates are located in the `Templates` folder. The following applies to the templates:
  - The templates extension shall be `.hbs`
  - The _build action_ property of the file shall be set to **None**
  - The _Copy to Output Directory_ property of the file shall be set to **Copy Always**. 