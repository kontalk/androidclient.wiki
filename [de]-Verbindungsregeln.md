## Übersicht

Von Kontalk gibt es zwei Varianten:

* *Google Play* Version
* *Basic* Version

## Google Play Version

Das ist die Version, welche die meisten Nutzer wünschen. Diese nutzt den Pushbenachichtigungsdienst von Google (GCM). Das verlangt, dass Google-Play-Dienste installiert sind und mindestens ein Google-Konto auf dem Gerät eingerichtet ist. In dieser Variante wird Kontalk die Serververbindung nach der Zeit trennen die bei *Verbindung trennen wenn ungenutzt* festgelegt wurde und ankommende Benachrichtigungen für eintreffende Nachrichten werden an den GCM übergeben.
Das ist die bevorzugte Verfahrensweise, weil es Batterieschonender ist als permanent mit dem Server verbunden zu bleiben. Optional kann Kontalk so konfiguriert werden dass die Verbindung zum Server nie getrennt wird (setzen Sie *Verbindung trennen wenn ungenutzt* zu *Nie*). In diesem Fall wird GCM nicht verwendet.

Wenn, aus welchem Grund auch immer, Kontalk scheitert eine Verbindung herzustellen (es wird 10 mal mit jeweils längeren Pausen versucht), werden die Verbindungsversuche eingestellt und ein Timer gestartet um es später zu versuchen ob es in der letzten Zeit eine GCM Benachrichtigung gab. Dieser Timer kann mit *Serververbindung wiederherstellen* eingerichtet werden.

## Basic Version

Die Basic Version ist diese, welche von F-Droid Nutzern installiert wird. Es wurde auf alle Google Komponenten verzichtet, also auch auf Pushbenachrichtigungen. Es ist standardmäßig so konfiguriert, dass die Verbindung nach einiger Zeit (*Verbindung trennen wenn ungenutzt* Einstellung) unterbrochen, und nach einer festgelegten Zeit (*Serververbindung wiederherstellen* Einstellung) wiederhergestellt wird. Verwenden Sie diese Version wenn es für Sie ausreichend ist, Nachrichten nicht sofort, sondern erst festgelegten Zeitintervallen abgerufen werden. Beachten Sie, dass Sie jeder Zeit die Option *Verbindung trennen wenn ungenutzt* auf *nie* setzen können.

## Weitere Hinweise

Bitte beachten Sie dass die oben beschriebenen Regeln nicht gelten so lange die App geöffnet im Vordergrund ist. Kontalk bleibt mit dem Server verbunden so lange sie es benutzen.

## Keep-alive

Gelegentlich wird Kontalk den Verbindungsstatus prüfen. Die App wird alle 30 Minuten ein Pingpacket senden (Es wird das Gerät aufwecken wenn es sich im Schlafmodus befindet) um den Verbindungsstatus zu überprüfen. Wenn es nach etwa einer Minute kein Antwort auf den Ping  gibt wird die Verbindung erneut aufgebaut. Es wird auch ein Ping gesendet wenn Sie Kontalk öffnen und die Verbindung wird erneut aufgebaut wenn der Server nicht bald antwortet.