# Dependencies
Repo: https://github.com/Kotlin/kotlinx.coroutines

```
def coroutines_version = x.y.z
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-core:$coroutines_version"
implementation "org.jetbrains.kotlinx:kotlinx-coroutines-android:$coroutines_version"
```

# Dispatchers
Coroutine contexts describes the thread which the coroutine will be started in.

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

## DI
You want to inject Dispatchers (generally into your ViewModels), so you are able to inject a test dispatcher during Unit Testing.