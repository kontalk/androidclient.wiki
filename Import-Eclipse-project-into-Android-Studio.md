
* in Android Studio select 'Import project'
 * select the directory of your kontalk eclipse project
 * next, select an empty directory where the project is copied into
 * next, just leave the default values selected
 * next, when ask to select the project folder of client-common-java select an arbitrary empty directory (we will deal with that later)
 * finish -> the project will be generated

* if youre using the Android SDK of Android studio install
 * Extras->Google Play Services
 * Extras->Google Repository

in the SDK manager.

* add client-common-java:
add the correct source folder to the 'android' section of you "app/build.gradle" file:

`sourceSets {`
        `main.java.srcDirs += '/path/to/client-common-java/src'`
`}`

* the old gcm.jar was replaced with a Gradle GMS dependency, undo that:
 * in the file 'app/build.grade' remove the line 

` "compile 'com.google.android.gms:play-services:+'" `

listed under dependencies.

 * copy the gcm.jar library of your old eclipse project into 'app/libs/' and add it to 'app/build.grade' :

`...`
`compile files('libs/gcm.jar')`

Done! Sync your project and run it, it should successfully compile now. 