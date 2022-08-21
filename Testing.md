# Dependencies
```
// Kotlin
def kotlin_version = "1.7.0"
testImplementation "org.jetbrains.kotlin:kotlin-test-common:$kotlinVersion"
testImplementation "org.jetbrains.kotlin:kotlin-test-annotations-common:$kotlinVersion"
testImplementation "org.jetbrains.kotlin:kotlin-test-junit:$kotlinVersion"

// Mockito
def mockito_version = "4.0.0"
testImplementation "org.mockito.kotlin:mockito-kotlin:$mockito_version"
testImplementation 'org.mockito:mockito-inline:2.13.0'

// Coroutines
testImplementation "org.jetbrains.kotlinx:kotlinx-coroutines-test:$coroutines"

// Turbine
def turbine_version = "2.1.0"
testImplementation "app.cash.turbine:turbine:$turbine_version"

// Truth
def truth_version = "1.1.3"
testImplementation "com.google.truth:truth:1.1.3"
```