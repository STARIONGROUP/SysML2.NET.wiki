# Code Generation

The SysML2.NET libraries are generated from the [SysML.ecore](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.ecore) ECore metamodel. We make use of convention and template based code generation to convert the information that is stored in the ECore model to various C# classes such as DTO's, POCO's, JSON serializers and much more. The Starion Group [EcoreNetto](https://ecorenetto.org) library is used to read the Ecore model. Handlebars templates are used to generate code using the [Handlebars.Net](https://github.com/Handlebars-Net/Handlebars.Net) library.

The code-generators are executed from the Unit test project called `SysML2.NET.CodeGenerator.Tests`. The generated code is verified (compared) against so-called `expected` classes. These are hand-coded and are used to implement a pattern that needs to be generated. An analysis of the SysML2 Ecore model has been performed to check that all the variations in data-types, multiplicity, inheritance etc. is covered. A number of classes have been selected for which `expected` classes need to be in place such that the generated code is properly covered. The following lists provides an overview of the various kinds of features which classes cover these features, hence which class needs to be included in the `expected` classes:

The following Value Type Feature can be found in the ECore model:

  - Boolean [1..1] : translates to C# bool 
  - Integer [1..1] : translates to C# int
  - Real [1..1]    : translates to C# double
  - String [1..1]  : translates to C# string
  - String [0..1]  : translates to C# string? (nullable)
  - String [0..*]  : translates to C# List<string>
  - Enum [0..1]    : translates to C# Enum? (nullable)
  - Enum [1..1]    : translates to C# Enum

The following Reference Type Feature multiplicities can be found in the ECore model:

  - [0..1] : POCO translates to `reference` of specified type | DTO translates to a `Guid?` (nullable)
  - [1..1] : POCO translates to `reference` of specified type | DTO translates to a `Guid`
  - [0..*] : POCO translates to `List<reference>` of specified type | DTO translates to a `List<Guid>`
  - [1..*] : POCO translates to `List<reference>` of specified type | DTO translates to a `List<Guid>`

The following containment (composite aggregation) Reference Type Feature multiplicities can be found in the ECore model:

  - [0..*] : POCO translates to `List<reference>` of specified type | DTO translates to a `List<Guid>`

These variations are covered by the following classes:
  - AnnotatingElement
  - Annotation
  - Comment
  - Connector
  - Dependency
  - Element (abstract)
  - Feature
  - Import (abstract) / NamespaceImport (concrete)
  - LiteralInteger
  - LiteralRational

> NOTE: The [ModelInspector](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Inspector/ModelInspector.cs) class is used to perform the beforementioned analysis of pattern variation.

# Code Generators

The following code-generators are present:
  - [HtmlDocsGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/EcoreHandleBarsGenerators/HtmlDocsGenerator.cs): generates HTML documentation
  - [CoreEnumGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/EcoreHandleBarsGenerators/CoreEnumGenerator.cs): generates enum C# files
  - [CoreDtoGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/EcoreHandleBarsGenerators/CoreDtoGenerator.cs): generates partial DTO C# class files
  - [CorePocoGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/EcoreHandleBarsGenerators/CorePocoGenerator.cs): generates partial POCO C# class files
  - [CoreDalPocoExtensionsGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/EcoreHandleBarsGenerators/CoreDalPocoExtensionsGenerator.cs): Generates static POCO extions used to derefernce the object graph based on DTO's
  - [CoreJsonDtoDeSerializerGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/HandleBarsGenerators/CoreJsonDtoDeSerializerGenerator.cs): generates JSON deserializer C# class files
  - [CoreJsonDtoSerializerGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/HandleBarsGenerators/CoreJsonDtoSerializerGenerator.cs): generates JSON serializer C# class files
  - [CoreDtoDictionaryReaderGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/HandleBarsGenerators/CoreDtoDictionaryReaderGenerator.cs): generates Dictionary<string, Object> Reader C# class files 
  - [CoreDtoDictionaryWriterGenerator](https://github.com/STARIONGROUP/SysML2.NET/blob/development/SysML2.NET.CodeGenerator/Generators/HandleBarsGenerators/CoreDtoDictionaryWriterGenerator.cs): generates Dictionary<string, Object> Writer C# class files

  > NOTE: the structure of a code-generator is described [[here|Code-Generator-Structure]].