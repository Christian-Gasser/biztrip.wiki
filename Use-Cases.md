# Use Cases

Ich habe mich für folgende Use Cases entschieden:

### Registrieren & Anmelden
_Mitarbeiter können sich auf der Webseite mit ihrem Vorname, Nachname, Benutzername und Passwort registrieren und sich mit dem Benutzername und Passwort anmelden._

Über ein Registrierungsformular können sich die Mitarbeiter für die Webseite registrieren und sich als User im JSON Server hinzufügen. Dieses Formular wird bevor es gesendet wird von der React App validiert (auch geschaut, ob der Username schon existiert). Für die Authentifizierung des JSON Servers habe ich [json-server-auth](https://www.npmjs.com/package/json-server-auth) verwendet.

### Verwaltung von Anmeldungen für Business Trips
_Angemeldete User können sich für Trips Anmelden und ihre Anmeldungen verwalten. Sie können dabei auswählen in welchen Meetings sie dabei sind._

Als angemeldeter User kann man sich für Business Trips über ein Formular anmelden und im Tab "Anmeldungen" diese Verwalten. Dort kann man 

### Verwaltung für Business Trips
_Admin User können Business Trips und die dazugehörende Meetings hinzufügen, bearbeiten und löschen._

Wenn im User das Attribut accountType den Wert "admin" enthält kann der User  Meetings über Formulare hinzufügen, bearbeiten und löschen. AccountType ist normalerweise als "user" definiert und kann nur in db.json zu "admin" geändert werden.
