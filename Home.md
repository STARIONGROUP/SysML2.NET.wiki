SysML2.NET is a .NET implementation of the [OMG SysML2 specification](https://github.com/Systems-Modeling/SysML-v2-Release). SysML2.NET is an SDK that provides a number of libraries as well as a reference implementation in the form a web-application.

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=coverage)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_SysML2.NET&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_SysML2.NET)
[![Total alerts](https://img.shields.io/lgtm/alerts/g/RHEAGROUP/SysML2.NET.svg?logo=lgtm&logoWidth=18)](https://lgtm.com/projects/g/RHEAGROUP/SysML2.NET/alerts/)

# Installation

The packages are available on Nuget at:

project                          | Nuget
-------------------------------- | ------------
SysML2.NET                       | [![NuGet Badge](https://buildstats.info/nuget/SysML2.NET)](https://buildstats.info/nuget/SysML2.NET)
SysML2.NET.Serializer.Json       | [![NuGet Badge](https://buildstats.info/nuget/SysML2.NET.Serializer.Json)](https://buildstats.info/nuget/SysML2.NET.Serializer.Json)
SysML2.NET.Serializer.Dictionary | [![NuGet Badge](https://buildstats.info/nuget/SysML2.NET.Serializer.Dictionary)](https://www.nuget.org/packages/SysML2.NET.Serializer.Dictionary#readme-body-tab)
SysML2.NET.REST                  | [![NuGet Badge](https://buildstats.info/nuget/SysML2.NET.REST)](https://buildstats.info/nuget/SysML2.NET.REST)

The reference web-application is available on [docker-hub](https://hub.docker.com/r/rheagroup/sysml2.net.viewer), a demo version is available at http://viewer.sysml2.net.

The generated HTML based meta-model documentation is availabe on [docker-hub](https://hub.docker.com/r/rheagroup/sysml2.net.docs). A live version is available at https://modeldocs.sysml2.net. 

# Solution Structure

The solution structure is as follows:

  - Solution Items: VS2022 folder that contains files such as the project README, License information, GitHub actions and more.
  - SysML2.NET: A netstandard2.0 class library that is a .NET implementation of the OMG SysML v2 specification. Both the REST API classes (DTO and POCO) and SysML core classes (DTO and POCO) and enums are provided. Approximately 95% of the code in this library is generated using the `SysML2.NET.CodeGenerator` project.
  - SysML2.NET.CodeGenerator: A handlebars template code generator that used the [SysML.ecore](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.ecore) as input. The RHEA [ecorenetto](https://ecorenetto.org/) library is used to parse the [SysML.ecore](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/org.omg.sysml/model/SysML.ecore) model
  - SysML2.NET.CodeGenerator.Tests: [Nunit](https://nunit.org/) test suite for the SysML2.NET.CodeGenerator project. Used to run the code generators.
  - SySML2.NET.REST: A .NET implementation of the [OMG SysML v2 REST/HTTP PSM](https://github.com/Systems-Modeling/SysML-v2-API-Services)
  - SySML2.NET.REST.Tests: [Nunit](https://nunit.org/) test suite for the SysML2.NET.REST project.
  - SysML2.NET.Serializer.Dictionary: A dictionary-based serializer for the SysML v2 meta-model. 
  - SysML2.NET.Serializer.Dictionary.Tests: [Nunit](https://nunit.org/) test suite for the SysML2.NET.Serializer.Dictionary project.
  - SysML2.NET.Serializer.Json: A JSON serializer for the SysML v2 meta-model. 
  - SysML2.NET.Serializer.Json.Tests: [Nunit](https://nunit.org/) test suite for the SysML2.NET.Serializer.Json project.
  - SysML2.NET.Viewer: A [Blazor](https://dotnet.microsoft.com/en-us/apps/aspnet/web-apps/blazor) based web application used to interact with any implementation of the [OMG SysML v2 REST/HTTP PSM](https://github.com/Systems-Modeling/SysML-v2-API-Services).
  - SysML2.NET.Viewer.Tests: [Nunit](https://nunit.org/) test suite for the SysML2.NET.Viewer project.

# Build Status

GitHub actions are used to build and test the library

Branch | Build Status
------ | ------------
Master | ![Build Status](https://github.com/RHEAGROUP/SysML2.NET/actions/workflows/CodeQuality.yml/badge.svg?branch=master)
Development | ![Build Status](https://github.com/RHEAGROUP/SysML2.NET/actions/workflows/CodeQuality.yml/badge.svg?branch=development)

# License

The SysML2.NET libraries and reference web-application are provided to the community under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The solution contains files that contain information about the SysML2 metamodel which are distributed with the [GNU Lesser General Public License (LGPL) v3.0](https://opensource.org/licenses/LGPL-3.0).

# Contributions

Contributions to the code-base are welcome. However, before we can accept your contributions we ask any contributor to sign the Contributor License Agreement (CLA) and send this digitaly signed to s.gerene@rheagroup.com. You can find the CLA's in the CLA folder.