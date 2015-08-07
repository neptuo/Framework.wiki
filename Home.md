This repository contains base framework libraries which are used as mscorlib extensions.

* [[Activators|Activators]]
* [[Behaviors|Behaviors]] (Neptuo.Behaviors)
* [[Bootstrap|Bootstrap]] (Neptuo.Bootstrap)
* [[Compilers|Compilers]]
* [[Converters|Converters]]
* [[Exceptions|Exceptions]]
* [[FileSystems|FileSystems]]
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

Main assembly used in all projects is Neptuo.dll. This assembly contains reusable multi-purpose contracts and implementations. The only reference is to System.Core and never any other reference will be added. So adding this assembly to a project doesn't trigger adding any dependencies.