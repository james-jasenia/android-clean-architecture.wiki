# Interface
```
interface API {
    @GET("/anyPath/")
    suspend fun anyGetRequest() : Response<DTO>
}
```

# Utils
- Kotlin data class from JSON 