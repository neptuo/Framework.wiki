**Observables** provides implementations of `INotifyPropertyChanged`, `INotifyCollectionChanged` and other WPF based contracts. 

For defining observable objects, those that implement `INotifyPropertyChanged`, simply extend from `ObservableObject`. There is defined protected method `RaisePropertyChanged` for raising property changed event. For simplicity, this methods uses `CallerMemberNameAttribute` to implicitly get caller property name to raise event for. If needed, implicit value can be replaced by use defined.

Standard `ObservableCollection` from System.dll is extended by `AddRange` method and by raising `Count` property changed event on adding items. Beside this collection, there is also `ObservableDictionary` and `SortableObservableCollection`.