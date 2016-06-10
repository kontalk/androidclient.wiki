Могуће је примати „push“ обавештења без Гуглових облак-порука или Гуглових Плеј услуга (*Google Cloud Messaging*/*Google Play Services*) на уређају, користећи [FakeGApps]  (https://github.com/thermatk/FakeGApps) и [µg GmsCore](https://github.com/microg/android_packages_apps_GmsCore) + [GsfProxy](https://github.com/microg/android_packages_apps_GsfProxy) како је објашњено овде: https://github.com/thermatk/FakeGApps

Потребно је:
* Андроид 4.0+ уређај без Гуглових апликација
* *Xposed* радни оквир за ваш уређај: http://repo.xposed.info/
* *FakeGApps* модул за *Xposed*: https://github.com/thermatk/FakeGApps/releases
* *BlankStore* или *FakeStore*: https://github.com/mar-v-in/BlankStore или https://github.com/microg/android_packages_apps_FakeStore
* само за *BlankStore*: Гугл налог или ГНУ/Линукс или ОС Икс рачунар да бисте могли да покренете овај генератор ИД-а (само једном): http://forum.xda-developers.com/attachment.php?attachmentid=3392935&d=1436186022 (постоји и слична алатка за Виндоуз негде на *XDA* форуму)
* *GmsCore*: https://github.com/microg/android_packages_apps_GmsCore
* *GsfProxy*: https://github.com/microg/android_packages_apps_GsfProxy
* Контак (издање са Гуглове Плеј продавнице): https://github.com/kontalk/androidclient/releases

Све је објашњено на [главној страници *FakeGApps* модула](https://github.com/thermatk/FakeGApps), али у случају да требате друга упутства, IzzyOnDroid је описао процедуру детаљније овде: https://android.izzysoft.de/articles/named/android-without-google-5a