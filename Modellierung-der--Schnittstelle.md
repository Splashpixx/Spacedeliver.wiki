# Ressourcen

Die Ressourcendefinition wurde von unserem überarbeitetem Domeinmodell sowie unserer Projektbeschreibung abgeleitet.
Da unser Domainmodell einen Kreislauf besaß war es einfacher die einzelnen Ressource herauszuleiten. 
Links oben konnte man bei dem Nutzer/in anfangen (Ressource: Kunde) der eine Bestellung tätigt (Ressource: Bestellung) die daraufhin an einem Lieferanten (Ressource: Lieferant). Nachdem der Lieferant die Bestellung annimmt bekommt er eine Liste an verfügbaren Einkaufsläden, die für die Bestellung am geeignetsten sind (Ressource: Einkaufsladen).
Des weiteren konnte man die Ressource Produkte aus der Bestellung Ressource ableiten.


* Nutzer
  * Vor/Nachname
  * ID
  * Alter
  * Alter
  * Username
  * Kunde
    * Adresse
    * Bezahlmittel
  * Lieferant
    * Smartphone
    * Fortbewegungsmittel
    * Personal-Score
    * Status (Beschäftigt oder Verfügbar)
* Produkte
  * ID
  * Art
  * Preis
  * Gewicht
  * Standartmenge
* Einkaufsladen
  * ID
  * Öffnungszeiten
  * Produkte
* Bestellung
  * ID
  * Produkt
  * Gesamtpreis
  *Gewicht
