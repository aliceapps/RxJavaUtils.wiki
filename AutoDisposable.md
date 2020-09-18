**AutoDisposable** class contains `CompositeDisposable` object with `LifecycleObserver`.<br/>
AutoDisposable should be used to add your disposable objects provided by `Observables`. When the lifecycle of container (activity, fragment) is moved to _**Destroyed**_ state, AutoDisposable will be automatically disposed.<br/>
To initialize AutoDisposable pass the _**lifecycle object**_ to its constructor.<br/><br/>
Example:<br/>
`AutoDisposable autoDisposable = new AutoDisposable(activity.getLifecycle());`<br/>
`AutoDisposable autoDisposable = new AutoDisposable(fragment.getLifecycle());`<br/>

It will create a new `CompositeDisposable` and subscribe to provided _**lifecycle**_.<br/><br/>
To add your disposable to CompositeDisposable use add() method.<br/>
Example:<br/>
`autoDisposable.add(flowableDisposable);`