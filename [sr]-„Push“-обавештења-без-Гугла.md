Могуће је примати „push“ обавештења без Гуглових облак-порука или Гуглових Плеј услуга (Google Cloud Messaging/Google Play Services) на уређају, помоћу [микроГ пројекта](https://microg.org/). Све је исцрпно објашњено на [њиховом викију](https://github.com/microg/android_packages_apps_GmsCore/wiki), али у основи биће вам потребно:

* Андроид 4.0+ уређај без Гуглових апликација са [закрпом за заваравање потписа](https://github.com/microg/android_packages_apps_GmsCore/wiki/Signature-Spoofing) 
* Језгро микроГ услуга (*microG Services Core*), микроГ Продавница (*microG Store (FakeStore)*) и опционо Прокси радног оквира микроГ услуга (*microG Services Framework Proxy*, потребан за старије апликације): https://microg.org/download.html
* Контак (издање са Гуглове Плеј продавнице): https://github.com/kontalk/androidclient/releases

Након инсталирања, поново покрените уређај и идите на микроГ поставке. Тапните на *Самопровера* да видите да ли је ваш систем исправно подешен за микроГ. Ако је све у реду, укључите Гуглове облак поруке и поставите интервал за проверу порука. На Андроиду 6 ћете можда морати да дате дозволу заваравања потписа апликацији *FakeStore*.

Ако не користите закрпљени прилагођени систем, заваравање потписа можете да омогућите коришћењем [FakeGApps](https://github.com/thermatk/FakeGApps) модула за Xposed. Опет, све је објашњено на [микроГ викију](https://github.com/microg/android_packages_apps_GmsCore/wiki/Signature-Spoofing), али у основи биће вам потребно још додатно и:

* Xposed радни оквир за ваш уређај: http://repo.xposed.info/
* FakeGApps модул за Xposed: https://github.com/thermatk/FakeGApps/releases

Све је објашњено на [главној страници FakeGApps модула](https://github.com/thermatk/FakeGApps), али у случају да требате друга упутства, IzzyOnDroid је описао процедуру детаљније овде: https://android.izzysoft.de/articles/named/android-without-google-5a.

**НАПОМЕНА:** Коришћење [BlankStore апликације](https://github.com/mar-v-in/BlankStore) није препоручиво јер је њен развој заустављен.