Ich habe mich entschieden, eine App zu entwickeln, die Menschen unterstützt, die mit dem Rauchen aufgehört haben. Mit der App kann man sein rauchfreies Leben verfolgen und sehen, wie viel Geld man bereits gespart hat. Zudem lassen sich Rückfälle dokumentieren, und durch übersichtliche Statistiken behält man jederzeit den Überblick über den eigenen Fortschritt.

Aufgabe 1: 

A:


<img width="833" height="436" alt="image" src="https://github.com/user-attachments/assets/d1fc86ed-2650-4e70-8a4a-9be0508816fa" />



B: Die App verwendet Firebase Firestore als persistente Storage.
Darin werden alle Benutzerdaten dauerhaft gespeichert – z. B. das Startdatum des Rauchstopps, Anzahl gerauchter Zigaretten, etc. 
Zur Authentifizierung wird Firebase Authentication eingesetzt.
Jeder Benutzer kann sich mit E-Mail und Passwort registrieren und anschliessend anmelden.
Dies sorgt für Datenschutz und eine klare Trennung der Benutzerprofile.


C: Testplan für die App: 

* Registrierung mit gültigen Daten → Konto erstellt, Dashboard

* Registrierung mit fehlendem Feld → Fehlermeldung

* Login korrekt → Dashboard

* Login falsches PW → Fehlermeldung

* Dashboard zeigt korrekte „rauchfrei seit X Tagen“

* Rückfall speichern → Dashboard/Statistik aktualisiert

* Statistik listet alle Einträge korrekt

* Nach App-Neustart und Login sind Daten noch vorhanden



