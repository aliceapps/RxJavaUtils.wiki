In the class where BaseSchedulerProvider should be initialized:<br/>
`@Inject`<br/>
`BaseSchedulerProvider provider; ` <br/>

### Hilt module:

    @Module
    @InstallIn(ActivityComponent.class)
    public abstract class SchedulerModule {

      @NotNull
      @Provides
      public static MainSchedulerProvider provideScheduler() {
          return new MainSchedulerProvider();
      }

      @NotNull
      @Provides
      public static BaseSchedulerProvider provideBaseScheduler() {
          return new MainSchedulerProvider();
      }
    }