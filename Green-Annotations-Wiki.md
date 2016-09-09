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
IntelliJ has built in Maven support, so you can just import the Maven project (Hint: select the root directory, where the top-most `pom.xml` file is located).  
The Maven import already does most of the setup, but there are some settings, that we need to adjust after the project import.

* Project Structure
  * Platform Settings
    * SDKs: check that you have a valid JAVA SDK and a valid Android SDK for platform 17. If not, add them.  
      **IMPORTANT**: after adding the Android SDK, you may need to restart the IDE see [Stackoverflow: I can't get IntelliJ to recognise my Android SDK](http://stackoverflow.com/a/28785805/6287240)
* Project
  * set the default `Project SDK` to a Java 1.8 SDK
  * set the project language level to: `7 - Diamonds, ARM, multi-catch etc.`
* Facets
  * Android (green-annotations-test)
    * Structure
      * Manifest file: correct the path to reference the `AndroidManifest.xml` file in `src/main`
      * Resources directory: correct the path to reference the `res` directory in `src/main`
    * Maven: deactivate the following check-boxes, so that our changes in the `Structure` tab-sheet will not get overwritten when we re-import the configuration from the maven `pom.xml` files
      * `Manifest file path`
      * `Resources directory path`
 
    






