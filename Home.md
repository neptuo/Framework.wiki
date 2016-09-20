This repository contains various framework/reusable libraries. From mscorlib extensions through file system abstractions, logging and localization to facades for validation, command and query handling. 

The list below shows most of them, those with name in parenthesis are placed in separate projects, the others are in the project `Neptuo` (the name in the parentheses means nuget/assembly name).

* [[Activators|Activators]]
* [[Behaviors|Behaviors]] (Neptuo.Behaviors)
* [[Bootstrap|Bootstrap]] (Neptuo.Bootstrap)
* [[Commands|Commands]] (Neptuo.Commands)
* [[Compilers|Compilers]]
* [[Converters|Converters]]
* [[Events|Events]] (Neptuo.Events)
* [[EventSourcing|EventSourcing]] (Neptuo.EventSourcing)
* [[Exceptions|Exceptions]]
* [[FileSystems|FileSystems]] (Neptuo.FileSystems)
* [[Identifiers|Identifiers]]
* [[Jobs|Jobs]] (Neptuo.Jobs)
* [[Localization|Localization]]
* [[Logging|Logging]]
* [[Migrations|Migrations]] (Neptuo.Migrations)
* [[Models|Models]] (Neptuo.Models)
* [[Models.Deleters|Models.Deleters]] (Neptuo.Models.Deleters)
* [[Models.Features|Models.Features]] (Neptuo.Models.Features)
* [[Observables|Observables]] (Neptuo.Observables)
* [[Operations|Operations]] (Neptuo.Operations)
* [[PresentationModels|PresentationModels]] (Neptuo.PresentationModels)
* [[Queries|Queries]] (Neptuo.Queries)
* [[Reflection|Reflection]]
* [[StateMachines|StateMachines]]
* [[Tokens|Tokens]]
* [[Validators|Validators]] (Neptuo.Validators)

And some proposals for the future.

* [[Data.Sql|Data.Sql]] (Neptuo.Data.Sql)
* [[Formatters|Formatters]] (Neptuo.Formatters)
* [[EventSourcing|EventSourcing]] (Neptuo.EventSourcing)

**Neptuo**

Main assembly used in all projects is Neptuo.dll. This assembly is designed as common extensions to mscorlib and contains reusable multi-purpose contracts and implementations. The only reference is to System.Core and never any other reference will be added. So adding this assembly to a project doesn't trigger adding any other dependencies.

When feature library is designed, contracts and 'default' implementations, those that doesn't required any other dependencies than System.Core and dependencies required by the contracts, are always places inside main assembly. Any other implementations are placed into 'implementation specific' libraries. For e.g.:

* _IDependencyProvider_ contract is placed inside `Neptuo`, but Unity implementation, which required Unity nuget package, is placed in `Neptuo.Activators.Unity`.
* _Commands_ contracts are places inside `Neptuo.Commands` with 'default' and dependency (container) implementations, but HTTP based implementations are placed inside `Neptuo.Commands.Http`.

**Compilation to javascript**

Most of the projects are also compiled to javascript using [SharpKit](http://sharpkit.net/). This compilation is modified by [SharpKit.UnobtrusiveFeatures](https://github.com/maraf/SharpKit.UnobtrusiveFeatures) and `Neptuo.build.targets`. 

This way, we can shared most utils between server and client development. Non of the projects references SharpKit libraries, so only smooth integration is done. Compilation is realized by `Exugin` XML configuration placed in project root.

Javascript files will be released in separate nuget package with suffix js, for e.g.: `Neptuo.Validators.js`.

**Neptuo.build.targets**

Extends project by exporting assemblies, pdbs, xmldoc, javascripts and nuget packages to folder `artifacts` in repository root. Also by defining 'compilation constant' named 'Javascript' enables exporting library to javascript.