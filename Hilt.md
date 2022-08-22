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
```
@HiltViewModel
class AnyViewModel @Inject constructor(
    private val anyUseCase: AnyUseCase,
    private val dispatchers: DispatcherProvider
) : ViewModel() {
```

# @HiltAndroidApp
@HiltAndroidApp
class AnyApplication: Application()

# @AndroidEntryPoint
```
@AndroidEntryPoint
class BeersListActivity: AppCompatActivity() {
    private val viewModel: GetBeersViewModel by viewModels()
}
```

# Dealing with multiple types
You can use `@Named` to differentiate between identical types in your `AppModule`.

```
@Provides
@Singleton
fun providesService(@Named("dependency1") name: String): AnyType {
    return AnyType(name: name)
}

@Provides
@Singleton
@Named("dependency1")
fun providesName1() = "name1"

@Provides
@Singleton
@Named("dependency2")
fun providesName2() = "name2"
```

# @Inject 
## construct()
```
class BeersRepositoryImpl @Inject constructor(
    private val api: PunkApi
) : BeersRepository
```

## field
```
class BeersRepositoryImpl() : BeersRepository {

    @Inject
    private lateinit var anyService: AnyService
}
```

# Lazy
You can use lazy injection when your objects depend on other objects that are not known at compile time.