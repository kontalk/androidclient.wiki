## Kan ik Kontalk's Android permissies vertrouwen? ##

Kontalk is een open source project, en dus is de broncode voor iedereen beschikbaar om te lezen en na te kijken. Elke permissie die Kontalk aan vraagt is nodig voor een correct werking.
Echter, als je de voorgebouwde apk van de [Play Store](https://play.google.com/store/apps/details?id=org.kontalk) niet vertrouwd, kun je het van [F-Droid](http://f-droid.org/repository/browse/?fdid=org.kontalk) downloaden: zij bouwen hun apps direct van de broncode.

## Permissies ##

### android.permission.ACCESS_NETWORK_STATE ###
Wordt gebruikt om te kijken of het netwerk beschikbaar is zodat de achtergronddienst op het goede moment gestart of gestopt kan worden.

### android.permission.AUTHENTICATE_ACCOUNTS ###
Wordt gebruikt zodat een Kontalk account geauthentiseerd kan worden.

### android.permission.CALL_PHONE ###
Wordt gebruikt door het bel menu om een contact direct te bellen.

### android.permission.GET_ACCOUNTS ###
Wordt gebruikt om een lijst van Kontalk accounts op het apparaat op te halen (momenteel wordt slechts een account ondersteund, maar de permissie is toch nodig).

### android.permission.INTERNET ###
Wordt gebruikt voor internet toegang.

### android.permission.MANAGE_ACCOUNTS ###
Wordt gebruikt om Kontalk accounts aan Android toe te voegen of te verwijderen.

### android.permission.READ_CONTACTS ###
Wordt gebruikt om contacten te lezen en te kijken welke contacten Kontalk gebruiken. Enkel hashes van telefoonnummers worden naar de server gestuurd.

### android.permission.READ_EXTERNAL_STORAGE ###
Wordt gebruikt om media op de externe opslag te kunnen versturen naar andere gebruikers.

### android.permission.READ_PHONE_STATE ###
Wordt gebruikt in het registratiescherm om het telefoonnummer alvast in te vullen.

### android.permission.READ_SYNC_SETTINGS ###
Wordt gebruikt om te kijken of contact synchronisatie aan staat.

### android.permission.READ_SYNC_STATS ###
Wordt gebruikt om te kijken of contacten momenteel gesynchroniseerd worden.

### android.permission.RECEIVE_BOOT_COMPLETED ###
Wordt gebruikt om de gebruiker op ongelezen berichten te attenderen na het opstarten van het apparaat.

### android.permission.USE_CREDENTIALS ###
Wordt gebruikt om het Kontalk authenticatie token te lezen en mee op de server in te loggen.

### android.permission.VIBRATE ###
Wordt gebruikt om te vibreren als een nieuw bericht wordt ontvangen.

### android.permission.WAKE_LOCK ###
Wordt gebruikt om het apparaat aan te houden zo lang verbonden met de dienst of tijdens actieve gesprekken. Kontalk laat het scherm nooit aan staan, enkel het apparaat.

### android.permission.WRITE_CONTACTS ###
Wordt gebruikt om het Kontalk adres aan Kontalk contacten van geregistreerde vrienden toe te voegen.

### android.permission.WRITE_EXTERNAL_STORAGE ###
Wordt gebruikt om ontvangen media op te slaan.

### android.permission.WRITE_SYNC_SETTINGS ###
Wordt gebruikt tijdens de registratie om synchronisatie voor het Kontalk account in te schakelen (de hoofd synchronisatieinstelling wordt niet gewijzigd).

### com.google.android.c2dm.permission.RECEIVE ###
Wordt gebruikt voor push notificaties.

### org.kontalk.permission.C2D_MESSAGE ###
Wordt gebruikt voor push notificaties.

### com.android.vending.BILLING ###
Wordt gebruikt om in de app te kunnen doneren.