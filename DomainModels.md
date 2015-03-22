**DomainModels** provides contracts for modeling domain models and accessing them. Each domain model implementes interface `IDomainModel<TKey>`, where TKey is type implementing `IKey`. 

Instance of this `TKey` uniquely identifies domain model. Based on this, there interfaces for loading model by `IReadOnlyRepository` and saving by `IRepository`.

### Keys

Interface `IKey` abstract values that uniquely identifier instance of domain model. In the most common scenario, this is realized by ID field/column, so common `Int32Key` with ID property is included. But advanced scenarios may include more fields and can be use-case specific, so `IKey` provides abstract to group thes fields together for simple and straight forward key identification.

### Domain repositories

Domain models are designed for editing values (and optionaly showing detail of single item). With this in mind, repositories typically supports two actions, loading instance by key, and saving/creating existing/new instance. 

For these purposes, there are designed to generic interfaces, one for reading only (`IReadOnlyRepository`), and one with supported for saving changes (`IRepository` which extends `IReadOnlyRepository`). These interfaces takes as generic arguments type of domain model and type of key.