
In unserem Projekt geht es um einen Service bei dem eine Person über eine Art App Nahrungsmittel, Hygiene Artikel und sonstiges bestellt kann.
Jedoch geht die Bestellung nicht an den Supermarkt, sondern an eine dritte Person,
diese Person hat sich im Voraus bei der App registriert und wurde als vertrauenswürdig¹ eingestuft.
Im Fall, dass die Person den Bestellungsauftrag innerhalb von 20 sec annimmt bekommt er die Liste mit Materialien, die er einkaufen soll. <br>
Befindet sich der Lieferant an der Kasse des Supermarktes so muss er nicht mit seinem eigenen Geld zahlen, sondern muss mit der ihm bereitgestellten „wallet Card “ bezahlen.
Dies ist eine bereitgestellte virtuelle MasterCard die nur genug Geld für den Einkauf besitzt.
Dies funktioniert wie folgt: Die bestellende Person hat ihr PayPal/Master Card mit seinem account verlinkt, sobald er auf bestellen drückt wird dieser Betrag bei ihm abgebucht und das System schreibt dem Lieferanten den Betrag gut den er benötigt.
Erst nachdem das System eine Wert Veränderung bei der bereitgestellten „wallet Card“ bemerkt wird die genaue Lieferadresse der bestellenden Person freigegeben und die routenfürung öffnet sich<br>
Nachdem der Lieferant bezahlt hat bekommt der Kunde ein Status update und kann per GPS sehn wo sich der Lieferant befindet, gleichzeitig wird ein von einem Algorithmus ausgerechneter Timer gestartet der dem Besteller zeigt wie lange seine Lieferung in etwa braucht. Benötigt der Lieferant mehr als die angegebene Zeit bekommt er Abzüge von seiner Vergütung außerdem verschlechtert sich sein PersonalScore². <br>
Nachdem der Lieferant die Bestellung abgegeben hat drückt er den [Deliverd] Botton, danach kann der Kunde bestätigen ob seine wahre vollständig angekommen ist und gegebenenfalls Trinkgeld geben.

| Thema | Radhouan | Domenic |
| :---         |     :---:      |    :---:      |
| Modelle   | 30     | 70    |
| Anwendungslogik    | 100       | 0      |
| Modellierung der Schnittstelle    | 0       | 100      |
| Externer Web Service    | 0       | 100      |
| index.js    | 0       | 100      |
| Server.js    | 0       | 100      |
| config.js    | 0       | 100      |
| data.js    | 0       | 100      |
| helpers.js    | 0       | 100      |
| handlers.js    | 5       | 95      |
| Json. "Einrichtung"    | 0       | 100      |
| User-Handlers    | 0       | 100      |
| token-Handlers    | 0       | 100      |
| delivers-Handler    | 65       | 35      |
| Cart-Handlers    | 0       | 100      |
| Menue-Handlers    | 0       | 100      |
| Purchase-Handlers    | 0       | 100      |
| Externe API Mastercard    | 0       | 0      |
| Externe API Stripe    | 0       | 100      |
| Externe API Mailgun    | 0       | 100      |

