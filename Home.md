This repository contains base framework libraries which are used as mscorlib extensions.

* [[Activators|Activators]]
* [[Behaviors|Behaviors]] (Neptuo.Behaviors)
* [[Bootstrap|Bootstrap]] (Neptuo.Bootstrap)
* [[Compilers|Compilers]]
* [[Converters|Converters]]
* [[Exceptions|Exceptions]]
* [[FileSystems|FileSystems]] (Neptuo.FileSystems)
* [[Identifiers|Identifiers]]
* [[Localization|Localization]]
* [[Logging|Logging]]
* [[Migrations|Migrations]] (Neptuo.Migrations)
* [[Models|Models]] (Neptuo.Models)
* [[Models.Features|Models.Features]] (Neptuo.Models.Features)
* [[Observables|Observables]] (Neptuo.Observables)
* [[PresentationModels|PresentationModels]] (Neptuo.PresentationModels)
* [[Reflection|Reflection]]
* [[Services.Commands|Services.Commands]] (Neptuo.Services.Commands)
* [[Services.Deleters|Services.Deleters]] (Neptuo.Services.Deleters)
* [[Services.Events|Services.Events]] (Neptuo.Services.Events)
* [[Services.Jobs|Services.Jobs]] (Neptuo.Services.Jobs)
* [[Services.Operations|Services.Operations]] (Neptuo.Services.Operations)
* [[Services.Queries|Services.Queries]] (Neptuo.Services.Queries)
* [[Services.Validators|Services.Validators]] (Neptuo.Services.Validators)
* [[StateMachines|StateMachines]]
* [[Tokens|Tokens]]

**Neptuo**

Main assembly used in all projects is Neptuo.dll. This assembly is designed common extensions to mscrolib and contains reusable multi-purpose contracts and implementations. The only reference is to System.Core and never any other reference will be added. So adding this assembly to a project doesn't trigger adding any other dependencies.

When feature library is designed, contracts and 'default' implementations, those that doesn't required any other dependecies than System.Core and dependencies required by the contracts, are always places inside main assembly. Any other implementations are placed into 'implementation specific' libraries. For e.g.:

* _IDependencyProvider_ contract is placed inside `Neptuo`, but Unity implementation, which required Unity nuget package, is placed in `Neptuo.Activators.Unity`.
* _Commands_ contracts are places inside `Neptuo.Services.Commands` with 'default' and dependency (container) implementations, but HTTP based implementations are placed inside `Neptuo.Services.Commands.Http`.

**Compilation to javascript**

Most of the projects are also compiled to javascript using [SharpKit](http://sharpkit.net/). This compilation is modified by [[SharpKit.Exugin|SharpKit.Exugin]] and `Neptuo.build.targets`. 

This way, we can shared most utils between server and client development. Non of the projects references SharpKit libraries, so only smooth integration is done. Compilation is realized by `Exugin` XML configuration placed in project root.

Javascript files will be released in separate nuget package with suffix javascript, for e.g.: `Neptuo.Services.Validators.javascript`.

**Neptuo.build.targets**

Extends project by exporting assemblies, pds, xmldoc, javascripts and nuget packages to folder `artifacts` in repository root. Also be defining 'compilation constant' named 'Javascript' enables exporting library to javascript.