# Use Cases

Ich habe mich für folgende Use Cases entschieden:

### Registrieren & Anmelden
_Mitarbeiter können sich auf der Webseite mit ihrem Vorname, Nachname, Benutzername und Passwort registrieren und sich mit dem Benutzername und Passwort anmelden._
Über ein Registrierungsformular können sich die Mitarbeiter für die Webseite registrieren und sich als User im JSON Server hinzufügen. Dieses Formular wird bevor es gesendet wird von der React App validiert (auch geschaut, ob der Username schon existiert). Da ich bisher noch nie mit Authentifikation von JSON Server gearbeitet habe, habe ich mich entschieden keine echte Authentifikation zu verwenden. Stattdessen wird nach dem Anmelden auf der Webseite der User in einem State gespeichert. Um den User dort abzuspeichern wird nach dem absenden des Anmeldeformulars alle User gefetcht, durch den User Name den User herausgefiltert und überprüft, ob das Passwort stimmt. Somit ist die Webseite natürlich alles andere als sicher, aber wenn man die Webseite "normal" verwendet funktioniert sie.

### Verwaltung für Anmelden von Business Trips
_Angemeldete User können sich für Trips Anmelden und ihre Anmeldungen verwalten. Sie können dabei auswählen in welchen Meetings sie dabei sind._



### Verwaltung für Business Trips
_Admin User können Business Trips und die dazugehörende Meetings hinzufügen, bearbeiten und löschen._
