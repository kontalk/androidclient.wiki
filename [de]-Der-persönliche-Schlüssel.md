> Diese Seite befindet sich noch im Aufbau.

## Was ist der persönliche Schlüssel?
Überall in Kontalk werden Sie etwas, über einen *persönlichen Schlüssel*, Fingerabdrücke, Identitätsinformation und andere solche Dinge gelesen haben.

Nach Jahrzehnten, in dem Benutzernamen und Kennwörter verwendet wurden um sich zu identifizieren, sind diese Verfahren nicht mehr zeitgemäß: Angriffsmethoden werden jeden Tag komplizierter, deshalb müssen wir sicherere Verfahren verwenden, um einander zu identifizieren. Da kommt uns **Öffentliche-Schlüssel-Kryptografie** zu Hilfe.

## Öffentliche-Schlüssel-Kryptografie in einer Nussschale
Öffentliche-Schlüssel-Kryptografie ist eine relativ neu Art der Kryptografie. Es beinhaltet zwei Schlüssel, einen geheimen (der private Schlüssel, der zu jeder Zeit geheim bleiben muss) und einen öffentlichen (der öffentliche Schlüssel darf bzw. muss verteilt werden).

**Der öffentliche Schlüssel** wird vom Absender verwendet um Nachrichten an Sie zu **verschlüsseln**.  
**Der private Schlüssel** wird nur von Ihnen verwendet um diese Nachrichten zu **entschlüsseln**.

Auf diese Weise müssen Sie kein Geheimnis (z.B ein gemeinsames Kennwort) mit Ihren Freunden teilen.

## Wie hilft das bei der gegenseitigen Identifikation?
Ein persönlicher Schlüssel wird über eine eindeutige Nummer, genannt **Fingerabdruck**, identifiziert. Weil diese Zahl sehr lang ist, wird sie auf Hexadezimal-Basis umgewandelt und in einzelne Blöcke aufgeteilt, um das Lesen zu vereinfachen:

**37D0 E678 CDD1 9FB9 B182  B380 4C95 39B4 01F8 229C**

Wenn Sie eine Einladung von einem Benutzer bekommen, der mit ihnen chatten will, zeigt Kontalk Ihnen einen Fingerabdruck wie diesen. Um zu überprüfen, ob Ihr Freund tatsächlich der ist, der er/sie vorgibt zu sein, werden Sie mit ihm/ihr sprechen und fragen müssen (z.B Telefon oder von Angesicht zu Angesicht), ob sein/ihr Fingerabdruck zu dem passt, welcher bei der Einladung angezeigt wird (Man kann seinen eigenen Fingerabdruck auf dem Kontalk Startbildschirm sehen, wenn man "Menü > Mein persönlicher Schlüssel" wählt).