# Use Cases

Ich habe mich für folgende Use Cases entschieden:

### Registrieren & Anmelden
_Mitarbeiter können sich auf der Webseite mit ihrem Vorname, Nachname, Benutzername und Passwort registrieren und sich mit dem Benutzername und Passwort anmelden._

Über ein Registrierungsformular können sich die Mitarbeiter für die Webseite registrieren und sich als User im JSON Server hinzufügen. Dieses Formular wird bevor es gesendet wird von der React App validiert (auch geschaut, ob der Username schon existiert). Für die Authentifizierung des JSON Servers habe ich [json-server-auth](https://www.npmjs.com/package/json-server-auth) verwendet.

### Verwaltung von Anmeldungen für Business Trips
_Angemeldete User können sich für Trips Anmelden und ihre Anmeldungen verwalten. Sie können dabei auswählen in welchen Meetings sie dabei sind._

Als angemeldeter User kann man sich für Business Trips über ein Formular anmelden und im Tab "Anmeldungen" diese Verwalten. Dort kann man mit Formulare die Anmeldungen bearbeiten und löschen.

### Verwaltung für Business Trips
_Publisher User können Business Trips und die dazugehörende Meetings hinzufügen, bearbeiten und löschen._

Wenn der User über einen Button die Pusblisher Role anfordert wird ihm das Attribut isPublisher den Wert _true_ zugeordnet. Dann kann der User  Meetings über Formulare hinzufügen, bearbeiten und löschen. isPublisher ist normalerweise als _false_ definiert und kann nur in db.json zu "admin" geändert werden.
