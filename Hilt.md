# kapt
- Compile time injected (compared to a service locator at run time)
- 

# AppModule
You can declare the component that you want your dependencies injected into using the `@InstallIn(context)`.
Some examples include:
- SingletonComponent
- ActivityRetainedComponent
- ViewModelComponent
- ActivityComponent
- FragmentComponent
- ViewComponent
- ViewWithFragmentComponent
- ServiceComponent

In the `AppModule` you declare the strategy for constructing your dependencies.

```
@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun providePunkApi(): PunkApi {
        return Retrofit.Builder()
            .baseUrl(Constants.BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(PunkApi::class.java)
    }

    @Provides
    @Singleton
    fun provideBeersRepository(api: PunkApi) : BeersRepository {
        return BeersRepositoryImpl(api )
    }

    @Provides
    @Singleton
    fun providesGetBeersUseCase(repository: BeersRepository) : GetBeersUseCase {
        return GetBeersUseCase(repository)
    }

    @Provides
    @Singleton
    fun providesStandardDispatchers() : DispatcherProvider {
        return StandardDispatchers()
    }
}
```
# @HiltViewModel

# @AndroidEntryPoint

# @Singleton/@Provides

# @Inject construct()
```
class BeersRepositoryImpl @Inject constructor(
    private val api: PunkApi
) : BeersRepository
```