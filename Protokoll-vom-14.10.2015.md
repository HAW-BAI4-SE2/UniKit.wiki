# Tagespunkte
* Aktueller Stand
* Änderungen
* Präsentation am 20.10.15
* Weiteres

## Besprechung
1. Aktueller Stand
   * Jana
     * Diagramm überarbeitet
       * Was soll in welchem Diagramm modelliert werden?
       * Speziell: Genaue Schnittstellendefinition ins fachliche Modell?
     * Hibernate implementation fertig
   * Jonas
     * Schnittstellen fertig
     * ToDo: Initialisierung der SessionFactory mittels statischem Konstruktor
     * ToDo: Bisher kriegt der Student Kurse aller Fachrichtungen, Logik und Datenbankschema müssen   angepasst werden (siehe "Änderungen")
   * Andi
     * Datenbanken erstellt und befüllt
   * Thomas
     * Grundgerüst steht
     * ToDo: Auswahl der Kurse in Controller übergeben
     * ToDo: Persistierung mittels Hibernate

2. Änderungen
   * "Student" bekommt Attribut Studiengang (Fachbegriff undefiniert)
   * "Course" bekommt Attribut Studiengang
   * Zwischentabelle KursZuFachrichtung (Fachbegriff undefiniert)
     * Wichtig beispielsweise für WPs (studiengangsübergreifend)
   * Hibernate Mapping durch Annotationen in Models ersetzen -> Jana

3. Präsentation nächste Woche
     * Aufgabe 1: Liste der Teammitglieder -> Jana
     * Aufgabe 2: Projektplan reviewen/anpassen-> Jana
       * Was/Wann/Wer: An Meilensteinen orientiert, wird vor nächstem Meilenstein geplant
       * Rollen:
         * Andi: Projektleiter, Infrastrukturbeauftragter
         * Jana: Qualitätssicherung
         * Jonas: Chefdesigner technisch
         * Thomas: Chefdesigner fachlich
     * Aufgabe 3: Deployment des Prototypen -> Andi
     * Aufgabe 4: Statusbericht des Projekts -> Jonas
       *
    

4. Weiteres
   * Fertigstellung aller Branches bis Freitag Abend: Merge übers Wochenende -> Andi
     