## Kann ich den Berechtigungen vertrauen, die Kontalk verlangt? ##

Kontalk ist ein Open Source Projekt. Deshalb ist der gesamte Quellcode für jeden nachzulesen und zu überprüfen. Jede Berechtigung, die wir in der Kontalk Android App verwenden, ist notwendig, damit sie korrekt arbeitet. Wenn Sie jedoch der fertigen APK vom [Play Store](https://play.google.com/store/apps/details?id=org.kontalk) nicht wirklich trauen, können sie sie auch von [F-Droid](http://f-droid.org/repository/browse/?fdid=org.kontalk) herunterladen: dort wird bescheinigt, dass die Pakete direkt aus dem Quellcode erstellt wurden.

## Berechtigungen ##

### android.permission.ACCESS_NETWORK_STATE ###
Wird verwendet, den Netzwerkstatus zu überprüfen, um den Hintergrunddienst entsprechend zu starten/stoppen.

### android.permission.AUTHENTICATE_ACCOUNTS ###
Wird verwendet, um als ein Android Authenticator zu fungieren, wenn der Kontalkaccount in der Systemkonfiguration erstellt wird.

### android.permission.CALL_PHONE ###
Wird für den Anruf-Menüpunkt verwendet, um einen direkten Anruf mit dem Freund zu tätigen, mit dem Sie chatten.

### android.permission.GET_ACCOUNTS ###
Wird vom Account Authenticator benötigt vom um die Liste von Kontalkaccounts auf dem Gerät zu bekommen (es gibt zwar nur einen Account, es wird aber dennoch benötigt).

### android.permission.INTERNET ###
Internetzugriff (natürlich).

### android.permission.MANAGE_ACCOUNTS ###
Wird benötigt um Kontalkaccounts in die Systemkonfiguration hinzuzufügen bzw. zu entfernen.

### android.permission.READ_CONTACTS ###
Wird benötigt, um Kontakte auszulesen und zu prüfen welche davon bei Kontalk registriert sind. Es werden nur Hashes der Telefonnummern zum Server übertragen. Es wird keine Telefonnummer in Klartext gesendet.

### android.permission.READ_EXTERNAL_STORAGE ###
Wird benötigt, um den externen Speicher zu lesen wenn Mediendateien (z.B.Bilder) gesendet werden.

### android.permission.READ_PHONE_STATE ###
Wird im ersten Registrierungsbildschirm verwendet, um automatisch die Telefonnummer des Gerätes zu erkennen und in das Registrierungsformular einzutragen.

### android.permission.READ_SYNC_SETTINGS ###
Erlaubt Kontalk zu überprüfen, ob das Synchronisieren der Kontakte in den Systemeinstellungen aktiviert ist.

### android.permission.READ_SYNC_STATS ###
Wird benötigt, um zu prüfen ob das Synchronisieren der Kontakte gerade aktiv ist.

### android.permission.RECEIVE_BOOT_COMPLETED ###
Wird verwendet, um den Nutzer beim Start über ungelesene Nachrichten zu informieren. 

### android.permission.USE_CREDENTIALS ###
Wird benötigt, damit der Kontalk Beglaubigungstoken als Login zum Server benutzt werden kann.

### android.permission.VIBRATE ###
Wird benötigt, um die Vibration bei einer Benachrichtigung für ankommende Nachrichten einzuschalten.

### android.permission.WAKE_LOCK ###
Wird benötigt, um das Gerät wach zu halten, wenn es mit dem Dienst verbunden ist oder eine aktive Konversation im Gange ist. Beachten Sie, dass Kontalk niemals das Display angeschaltet lässt, sondern nur das Gerät.

### android.permission.WRITE_CONTACTS ###
Wird benutzt, um Kontalkeinträge für registrierte Freunde in die Android Kontakte zu schreiben.

### android.permission.WRITE_EXTERNAL_STORAGE ###
Wird benötigt, um heruntergeladenen Dateien (z.B.Bilder) zu speichern.

### android.permission.WRITE_SYNC_SETTINGS ###
Wird wärend der ersten Registrierung benutzt, um für den Kontalkaccount die automatische Synchronisation einzuschalten (Die Hauptsynchronisationseinstellungen bleiben dabei unberührt).

### com.google.android.c2dm.permission.RECEIVE ###
Wird für die Pushbenachrichtigungsfunktion benötigt.

### org.kontalk.permission.C2D_MESSAGE ###
Wird für die Pushbenachrichtigungsfunktion benötigt.

### com.android.vending.BILLING ###
Wird für die In App Spenden benötigt.