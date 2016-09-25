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
* build and install without tests: `mvn -Dmaven.test.skip=true install`

## IntelliJ IDE

### Project configuration
IntelliJ has built in Maven support, so you can just import the Maven project (Hint: select the root directory, where the top-most `pom.xml` file is located).  
The Maven import already does most of the setup, but there are some settings, that we need to adjust after the project import.

* _Project Structure_
  * _Platform Settings_
    * _SDKs:_ check that you have a valid JAVA SDK and a valid Android SDK for platform 17. If not, add them.  
      **IMPORTANT**: after adding the Android SDK, you may need to restart the IDE see [Stackoverflow: I can't get IntelliJ to recognise my Android SDK](http://stackoverflow.com/a/28785805/6287240)
* _Project_
  * set the default _Project SDK_ to a Java 1.8 SDK
  * set the _Project language level_ to: `7 - Diamonds, ARM, multi-catch etc.`
* _Facets_
  * _Android (green-annotations-test)_
    * _Structure_
      * _Manifest file_: correct the path to reference the `AndroidManifest.xml` file in `src/main`
      * _Resources directory_: correct the path to reference the `res` directory in `src/main`
    * _Maven_: deactivate the following check-boxes, so that our changes in the _Structure_ tab-sheet will not get overwritten when we re-import the configuration from the maven `pom.xml` files
      * _Manifest file path_
      * _Resources directory path_

now _Build_ - _Make Project_ should already work 

### Running JUnit tests
* open a test file: e.g. `green-annotations-test/src/test/java/com/tmtron/greenannotations/test/GreenEventBusActivityTest.java` 
* click _Run_ - _Run_ to execute the JUnit test  
  * when you see a window with 2 options, select the one at the bottom (with the 2 red/green arrows)
  * when you see this error:  `!!! JUnit version 3.8 or later expected`  
    you have to move the JUnit dependency before the Android dependency:
    * open _File_ - _Project Structure_ - _Project Settings_ - _Modules_
    * select _green-annotations-test_
    * go to the _Dependencies_ tab-sheet
    * move the JUnit dependency (`Maven: junit:junit:4.12`) to the very top (even before `Maven Android API 17 Platform`)
    * see [http://stackoverflow.com/a/2431427/6287240](Stackoverflow)

### Running Maven inside IntelliJ
* Open the Maven projects view: _View_ - _Tool Windows_  - _Maven Projects_
* Open the _Lifecycle_ node of an of the maven projects and then just double click any of the lifecycle events

## Gotchas
### Android SDK manager
When you update the SDK tools, it may fail and leave you with an empty `$ANDROID_HOME/tools` directory:  
see [Stackoverflow: Updating Android SDK: “A folder failed to be moved.”](http://stackoverflow.com/questions/8555131/updating-android-sdk-a-folder-failed-to-be-moved)  

### IntelliJ generate sources
This seems to depend on the order of the dependencies: when the `Android SDK` dependency comes after `Maven: org.androidannotations:androidannotations:4.1.0` then androidannotations-annotation processor is not run and the generated sources are missing.





