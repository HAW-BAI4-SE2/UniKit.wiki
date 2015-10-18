Aufbau der Bibliothek
* Package: `database.common.implementations`
  * beinhaltet eine Utility-Klasse `DatabaseConfigurationUtils` zum Erzeugen einer Datenbank-Konfiguration
* Package: `database.common.interfaces`
  * beinhaltet das Interface `DatabaseConfiguration` für die Datenbank-Konfiguration
* Package: `database.haw_hamburg.implementations`
  * beinhaltet eine Utility-Klasse `ImportDatabaseManager` zum Abrufen der Import-Daten
  * diese Utility-Klasse muss zuerst durch den Aufruf von `init(DatabaseConfiguration databaseConfiguration)` initialisiert werden
  * weiterhin bietet diese Klasse eine Methode `cacheData()` um die Daten der Datenbank in den Arbeitsspeicher zu laden. Diese Methode auch weitere Male aufgerufen werden, um den Cache zu aktualisieren. Ein Freigeben des Speichers (= Löschen des Caches) kann durch die Methode `uncacheData()` erfolgen.
* Package: `database.haw_hamburg.interfaces`
  * beinhaltet alle Interfaces für die Modelle der Import-Daten
* Package: `database.unikit.implementations`
  * vergleiche Package `database.haw_hamburg.implementations`
  * zusätzlich bietet die Utility-Klasse Methoden zum Erzeugen, Hinzufügen, Bearbeiten und Entfernen der systeminternen Daten
* Package: `database.unikit.interfaces`
  * beinhaltet alle Interfaces für die Modelle der systeminternen Daten