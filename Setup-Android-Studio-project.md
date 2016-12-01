> Please do not translate this page.

We don't handle versioning of IntelliJ metadata, so your setup of Android Studio will be partially manual.

* Clone the repository:

```shell
git clone https://github.com/kontalk/androidclient.git
cd androidclient
git submodule update --init
```

* Open Android Studio and select _Import project_

* Point it to the root directory of the repository

* Wait for Gradle to build and that's all!

Import should be pretty straightforward and automatic. If you have issues please report them, we'd be glad to help.  
Please **remember to run the submodule command** after cloning the project.