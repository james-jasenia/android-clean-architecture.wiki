# Interface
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