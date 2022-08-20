# Dependencies
Repo: https://github.com/Kotlin/kotlinx.coroutines

```
def coroutines_version = x.y.z
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:$coroutines_version"
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:$coroutines_version"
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
GlobalScope.launch {}
GlobalScope.launch {}
```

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

# Dependency Injection
You want to inject Dispatchers (generally into your ViewModels), so you are able to inject a test dispatcher during Unit Testing.

# Utilities
- Thread Name: `Thread.currentThread().name`