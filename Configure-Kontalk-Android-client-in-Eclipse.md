> Kontalk Android client has been ported to Gradle/Android Studio and it's **no more compatible with Eclipse**. This guide won't apply to the current source code, however it will be kept here for historical reasons and for people using Eclipse.

## **Setup Eclipse for Kontalk development**

First of all checkout Kontalk Android client from git repository with the following command:

```
git clone https://github.com/kontalk/androidclient.git
```

Open Eclipse and import the project you've just cloned. Go to File -> Import -> Existing project into workspace. As you can see the project contains a few build errors, don't panic, just proceed with this guide.

**You will need appcompat v7:**

1.  Add to your project http://developer.android.com/tools/support-library/setup.html#libs-with-res

2.  Rename the project to android-support-v7-appcompat

3. Now go to Kontalk project properties -> Android section and:
In Libraries section, android-support-v7-appcompat will be most probably marked with a red sign. Remove it and add it again selecting your imported android-support-v7-appcompat project.
Check that Android Build Target is API level 17 (4.2.2)

If the project has the following error message: "Jar mismatch, please fix your project dependencies" try to clean android-support-v7-appcompat project, and rebuild it.