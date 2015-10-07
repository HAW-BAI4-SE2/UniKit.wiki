# Interfaces
* **Benennung des Interfaces**
  * Einzahl und ohne Prefix
  * z.B. `Student`

# Implementierungen
* **Benennung der Klasse**
  * Camel-Case (erster Buchstabe großgeschrieben)
  * Name des Interfaces mit Postfix `Impl`
  * z.B. `StudentImpl`
* **Benennung von Attributen**
  * Camel-Case (erster Buchstabe kleingeschrieben)
  * z.B. `private String studentNumber;`
* **Benennung von Getter-Methoden**
  * Name des Attributes (jedoch erster Buchstabe großgeschrieben) mit Prefix `get`
  * z.B. `public String getStudentNumber();`
* **Benennung von Setter-Methoden**
  * Name des Attributes (jedoch erster Buchstabe großgeschrieben) mit Prefix `set`
  * Übergabeparameter benannt wie das Attribut
  * z.B. `public void setStudentNumber(String studentNumber);`