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

# Utils
- Kotlin data class from JSON 