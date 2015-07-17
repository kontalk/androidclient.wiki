Kontalk uses the **Gradle build system**, officially supported by Google.

Download Kontalk from sources using git:

  ```shell
git clone https://github.com/kontalk/androidclient.git
cd androidclient
git submodule update --init
```

Setup a Java keystore for signing. You can look for any tutorial on the Internet about it, [here is one](https://help.gamesalad.com/hc/en-us/articles/203081347-4-2-Creating-a-keystore).  
Set these environment variables:

```shell
RELEASE_STORE_FILE=/path/to/the/keystore/file
RELEASE_STORE_PASSWORD=keystore_password
RELEASE_KEY_ALIAS=alias_of_signing_key
RELEASE_KEY_PASSWORD=password_of_signing_key
```

Then run this command to assemble a release apk:

```shell
./gradlew assembleBasicRelease
```

Replace `Basic` with `Googleplay` if you want the Google Play version with push notifications.

You will find the assembled apk inside `app/build/outputs/apk/app-flavor-release.apk`.