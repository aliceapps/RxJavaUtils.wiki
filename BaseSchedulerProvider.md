**BaseSchedulerProvider** is an interface that provides 3 `Scheduler` methods:
* Scheduler io();
* Scheduler ui();
* Scheduler computation();

There are 3 classes that provide the implementation of these methods:
* MainSchedulerProvider
* TestSchedulerProvider
* TrampolineSchedulerProvider

### MainSchedulerProvider
MainSchedulerProvider provides the implementation of BaseSchedulerProvider that should be used in the project code.<br/><br/>
**`Scheduler io()`** method returns `Schedulers.io()`, a default, shared `Scheduler` instance intended for _**IO-bound work**_. More info [here](http://reactivex.io/RxJava/2.x/javadoc/io/reactivex/schedulers/Schedulers.html#io--).<br/>
**`Scheduler ui()`** method returns `AndroidSchedulers.mainThread()`, main application thread that should be used to update UI.<br/>
**`Scheduler computation()`** method returns `Schedulers.computation()`, a default, shared `Scheduler` instance intended for _**computational work**_. More info [here](http://reactivex.io/RxJava/2.x/javadoc/io/reactivex/schedulers/Schedulers.html#computation--)

### TestSchedulerProvider
TestSchedulerProvider provides the implementation of BaseSchedulerProvider that can be used in unit tests with custom test Scheduler.<br/><br/>
To initialize **TestSchedulerProvider** you should pass the test `Scheduler` that you're using in your tests to TestSchedulerProvider constructor.<br/>
`TestSchedulerProvider provider = new TestSchedulerProvider(customScheduler);`<br/>
All 3 methods of TestSchedulerProvider will return this custom test Scheduler.

### TrampolineSchedulerProvider
TrampolineSchedulerProvider privides the implementation of BaseSchedulerProvider that can also be used in unit tests.<br/><br/>
All 3 methods of **TrampolineSchedulerProvider** will return `Schedulers.trampoline()`, a default, shared Scheduler instance whose Scheduler.Worker instances _**queue work and execute them in a FIFO manner**_ on one of the participating threads. More info [here](http://reactivex.io/RxJava/2.x/javadoc/io/reactivex/schedulers/Schedulers.html#trampoline--)
