# Dependencies
Repo: https://github.com/Kotlin/kotlinx.coroutines

```
// Core Dependencies
def coroutines_version = 'x.y.z-any'
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:$coroutines_version"
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:$coroutines_version"
androidTestImplementation "org.jetbrains.kotlinx:kotlinx-coroutines-test:$coroutines_version"

// Lifecycle Dependencies
def arch_version = 'x.y.z-any'
implementation "androidx.lifecycle:lifecycle-viewmodel-ktx:$arch_version"
implementation "androidx.lifecycle:lifecycle-runtime-ktx:$arch_version"
```

# Coroutines
Multiple coroutines can be launched in a single thread. 
- delay (pause the coroutine)
- sleep (pause the entire thread)

## Launch
All coroutines need to be launched in a scope. There are many scopes you can launch a coroutine in. Some examples include:
- GlobalScope (lives as long as the application)
- lifecycleScope (lives as long as the components lifecycle)
- viewModelScope (lives as long as the view model)
```
GlobalScope.launch {}
lifecycleScope {}
viewModelScope {}
```

`GlobalScope` should be the last resort as their are far more appropriate scopes to choose from given your use case. The danger of using `GlobalScope` is that it is only destroyed when the app closes or the coroutine completes. This can cause memory leaks. Most of the time, you want to use lifecycle aware scopes.

# Dispatchers
Dispatchers can be used to control which context the coroutine will be launched.

## Contexts
There are four provided dispatchers:
- Dispatchers.Main (UI)
- Dispatchers.IO (Data/Network)
- Dispatchers.Default (Complex/Long Running Calculations)
- Dispatchers.Unconfined

You can also create a new thread:
- `newSingleThreadContext(name: "anyName")`

## Controlling Contexts
We can pass dispatchers into the launch method:
```
GlobalScope.launch(Dispatchers.ANY) { }
```

You are able to easily switch contexts:
```
GlobalScope.launch(Dispatchers.IO) {
    //perform network request (suspend fun)
    withContext(Dispatchers.Main) {
        //update UI
    }
}
```

## Thread Blocking
You can use `runBlocking` to block the thread the coroutine was initialised in. The most common use case for this is testing.

```
runBlocking {
    delay(anyDuration()) //Blocks the entire thread for anyDuration()
}
```

## Synchronous Coroutines
Use cases where you need to add synchronous behaviour to coroutines can be done via jobs. When you create a coroutines, you can store it as a job. Using the `join()` method you are able to suspend execution of a dependent coroutine until your initial coroutine has completed. This _might_ be useful alternative to daisy chaining queries and commands together.  
```
val job = GlobalScope.launch {
    //job behaviour
}

runBlocking {
    job.join()
    //Behaviour that is dependent upon job completing
}
```

You can also cancel routines using the `.cancel()` method to cancel jobs. Again, this could be useful to cancel a coroutine that is executing commands/queries that are no longer valid due to some event within the app. You may need to manually check within the coroutine if it has been cancelled if it is performing a long job. Coroutines will only cancel if they are suspended while cancel is being called.

The `withTimeout(anyDuration())` can be used to cancel any coroutine that takes longer to execute than anyDuration(). This is particularly helpful with network requests. In the example below, the coroutine will be cancelled and the network request will not complete.

```
GlobalScope.launch(anyDispatcher()) {
    withTimeout(anyDuration()) {
        anyNetworkReuquest_thatTakesLongerThanAnyDuration()
    }
}
```

## Async/Await
Async will return a `Deferred`. You can use `await()` to access the underlying value once the `async` scope has completed execution. The value of the last line in the async scope is what is returned as a `Deferred` wrapped type.
```
GlobalScope.launch(anyDispatcher()) {
    val answer1 = async { getRequestOne() }
    val answer2 = async { getRequestTwo() }
    Log.d(anyTag(), ${answer1.await()})
    Log.d(anyTag(), ${answer2.await()})
}
```

## Task
When using coroutines with framework such as Retrofit or Firebase, their suspend functions will return a `Task`. Similar to `Deferred`, you can access the underlying value by using the `await()` function. In cases of network calls, you might want to access the `Response` type rather than the value of a success, in order to handle errors. You can access the response object by using `.awaitResponse()`. This is not necessary if you make your Retrofit interface methods `suspend` functions that return a `Response`.

# Dependency Injection
You want to inject Dispatchers (generally into your ViewModels), so you are able to inject a test dispatcher during Unit Testing.

# Utilities
- Thread Name: `Thread.currentThread().name`
- Measure Block Duration: `let time = measureTimeMillis { //long running tasks }`