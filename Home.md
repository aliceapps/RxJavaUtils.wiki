### Current version: 1.0.1
RxJava utils provides utility classes that hepls implement rxJava to your android project.<br/>
Currently the library contains:
* custom Scheduler interface that provides different schedulers
* custom AutoDisposable class that provides `CompositeDisposable` with Lifestyle observer.

## How to implement
### BaseSchedulerProvider
Initialize [BaseSchedulerProvider](https://github.com/aliceapps/RxJavaUtils/wiki/BaseSchedulerProvider) object in the class where you plan to use jxJava.<br/>
You can initialize it directly in the class like this:<br/>
`BaseSchedulerProvider provider = new MainSchedulerProvider();`<br/><br/>
You can also use `Dagger` or `Hilt` for initialization. Hilt example is [here](https://github.com/aliceapps/RxJavaUtils/wiki/Hilt-initialization-example).<br/>
Inside rxJava `subscribeOn()` method call required `BaseSchedulerProvider` method.<br/>
Inside rxJava `observeOn()` method call required `BaseSchedulerProvider` method.<br/>

### AutoDisposable
Initialize [AutoDisposable](https://github.com/aliceapps/RxJavaUtils/wiki/AutoDisposable) object in the class where you plan to use jxJava.<br/>
You can initialize it with any object that contains lifecycle. Examples:<br/>
`AutoDisposable autoDisposable = new AutoDisposable(activity.getLifecycle());`<br/>
`AutoDisposable autoDisposable = new AutoDisposable(fragment.getLifecycle());`<br/><br/>
Add `Disposable` object provided by any `Observble` to initialized `AutoDisposable` object.<br/>
When lifecycle is moved to **Destroyed** state `AutoDisposable` will be automatically disposed. <br/>
Example:<br/>
`autoDisposable.add(flowableDisposable);`

## How to install the library
Add the dependency <br/>
`dependencies {`<br/>
`implementation 'io.github.aliceapps:rxjava-utils:Tag'` <br/>
`}`