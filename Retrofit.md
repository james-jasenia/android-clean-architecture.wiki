# Interface
```
interface API {
    @GET("/anyPath")
    suspend fun anyGetRequest() : Response<DTO>

    @GET("/anyPath")
    suspend fun anyGetRequest(@QUERY("key") key: String) : Response<DTO>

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


# Utils
- Kotlin data class from JSON 