# Building the project

# Prerequisites

## Maven
Maven is used as the build-system and must be installed: see [Apache Maven Installation](https://maven.apache.org/install.html)

## Android SDK
The project can also be built without Android SDK, but the Android SDK is required to run the tests. 
  * see [Android Studio - Download options - Get just the command line tools](https://developer.android.com/studio/index.html#downloads)
  * SDK build tools
  * API 17: SDK
* the `ANDROID_HOME` environment variable must be set  

## Building with Maven
* build and install with tests: `mvn install`
* build and install with tests: `mvn -Dmaven.test.skip=true install`

## Building with IntelliJ IDE
TODO



