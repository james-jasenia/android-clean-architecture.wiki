# Dependencies
```
    // Retrofit
    implementation 'com.squareup.retrofit2:retrofit:2.9.0'
    implementation 'com.google.code.gson:gson:2.8.9'
    implementation 'com.squareup.retrofit2:converter-gson:2.1.0'
    implementation 'com.squareup.okhttp3:okhttp:4.10.0'
```

# Interface
The interface defines all of your requests.

```
interface API {
    @GET("/anyPath")
    suspend fun anyGetRequest() : Response<DTO>

    @GET("/anyPath")
    suspend fun anyGetRequest(@Query("key") key: String) : Response<DTO>

    @POST("/anyPath")
    suspend fun login(@Body loginRequest: LoginRequest): Response<DTO>

    @DELETE("/anyPath")
    suspend fun delete(): Response<Any?>
    
}
```

# DTO
Model representing the models that API will return.
```
data class anyDTO {
     val anyProperty: Any
}
```

# DI/Construction
```
    @Provides
    @Singleton
    fun provideApi(): API {
        return Retrofit.Builder()
            .baseUrl(Constants.BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
            .create(API::class.java)
    }

```
# Repository Interface
This will live in your domain package and keep it decoupled from any concrete implementation of frameworks.
```
interface Repository {
    suspend fun anyGetRequest(): Result<DomainModel>
}
```

# Repository Implementation
```
class RepositoryImpl @Inject constructor(
    private val api: API
) : Repository {
    override suspend fun anyGetRequest(): Result<DomainModel> {
        val response = try {
            api.anyGetRequest()
        } catch(error: IOException) {
            return Result.failure(error)
        } catch(error: HttpException) {
            return Result.failure(error)
        }

        return if(response.isSuccessful && response.body() != null) {
            val model = response.body()!!.map { it.toDomainModel() }
            Result.success(model)
        } else {
            Result.failure(Error())
        }
    }
}
```

# Utils
- Kotlin data class from JSON 