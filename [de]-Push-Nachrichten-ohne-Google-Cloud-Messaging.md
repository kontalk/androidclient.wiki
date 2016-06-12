Es ist möglich Push Nachrichten zu erhalten ohne Google Cloud Messaging/Google Play Dienste installiert zu haben, in dem man  [microG Project](https://microg.org/) nutzt. In [deren wiki](https://github.com/microg/android_packages_apps_GmsCore/wiki) (englisch) ist alles genau erklärt. Ein paar grundlegende Dinge werden aber benötigt:

* Ein Google-freies Android 4.0+ Gerät mit [signature spoofing patch](https://github.com/microg/android_packages_apps_GmsCore/wiki/Signature-Spoofing)
* microG Services Core, microG Store (FakeStore release) und optional microG Services Framework Proxy (Wird für ältere Applikationen benötigt): https://microg.org/download.html
* Kontalk (Google Play Version): https://github.com/kontalk/androidclient/releases

Nach der Installation müssen Sie das Gerät neu starten und zu den microG Einstellungen gehen. Nun *Self-Check* antippen um zu prüfen ob das Gerät korrekt eingerichtet ist um microG zu verwenden. Wenn alles in Ordnung ist aktivieren Sie Google Cloud Messaging und stellen den Abfrageintervall ein.  Auf Android-6 müssen Sie eventuell Berechtigungen zulassen um die Signatur zum FakeStore zu faken.(Hier ist eine bessere Übersetzung nötig)
Wenn Sie ein gepatchtes Custom ROM nutzen können Sie Signaturfaking aktivieren in dem Sie [FakeGApps](https://github.com/thermatk/FakeGApps) Module for Xposed benutzen. Dies ist auch im [microG wiki](https://github.com/microg/android_packages_apps_GmsCore/wiki/Signature-Spoofing) erklärt. Weiterhin benötigen sie noch:

* Xposed Framework für Ihr Gerät: http://repo.xposed.info/
* FakeGApps Xposed module: https://github.com/thermatk/FakeGApps/releases

Auf der FakeGApps [main page](https://github.com/thermatk/FakeGApps) ist alles erklärt. Wenn Sie weitere Anleitungen benötigen-IzzyOnDroid hat eine detailliertere Anleitung: https://android.izzysoft.de/articles/named/android-without-google-5a.

**ANMERKUNG:** Die Benutzung von [BlankStore](https://github.com/mar-v-in/BlankStore) wird nicht empfohlen, da die Weiterentwicklung eingestellt wurde.