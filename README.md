# fillout-make-telegram-automatisierung

No-Code-Automatisierung: Fillout-Formular → Make → Google Sheets → Telegram-Benachrichtigung. Erstellt nach einem 7-Tage-Webinar zur KI-Automatisierung.

## Über das Projekt

Dieses Projekt ist eine No-Code-Automatisierung. Ich habe es als
praktische Übung in einem 7-Tage-Webinar zur KI-Automatisierung
erstellt.

## Live-Demo

Die Fillout-Seite kann hier getestet werden:
https://forms.fillout.com/t/sp5VYuZ6MRus

Hinweis: Die Seite ist ein Beispiel (auf Englisch). Bitte nur
Testdaten eingeben.

## So funktioniert es

1. Eine Person trägt ihre Daten im Anmeldeformular von **Fillout** ein.
2. Die Person erhält eine Bestätigungs-E-Mail mit einem Dankeschön
   und dem Hinweis, dass ich mich innerhalb von 24 Stunden melde.
3. **Make** erkennt die neue Antwort automatisch.
4. Make speichert alle Angaben der Person in **Google Sheets**.
5. Ein **Telegram-Bot** schickt mir eine Nachricht mit dem Namen
   und der E-Mail-Adresse der Person.

## Screenshots

### Fillout
Die Seite besteht aus einem Teil. Hier sind beide Bildschirmfotos:

![Fillout, Teil 1](fillout-1.png)
![Fillout, Teil 2](fillout-2.png)

### Make-Szenario
![Make-Szenario](make-szenario.png)

## Telegram-Benachrichtigung

Bei jeder neuen Anmeldung sendet der Bot automatisch eine Nachricht
an mich. Sie enthält nur den Namen und die E-Mail-Adresse der
angemeldeten Person. Alle weiteren Angaben stehen in Google Sheets.

![Telegram-Nachricht](telegram-nachricht.png)

Der Text der Nachricht ist auf Ukrainisch, weil nur ich sie lese.

**Deutsche Übersetzung der Nachricht:**
> 🔥 Neue Therapie-Anmeldung: Test! 📧 E-Mail: Test

## Make-Blueprint

Die Datei `integration-fillout-forms.json` enthält den kompletten
Ablauf des Make-Szenarios. Sie kann in Make über „Import blueprint"
geladen werden. Zugangsdaten (Token, IDs) sind entfernt.

Die Datei `beispiel-anmeldungen.csv` enthält erfundene Beispieldaten.

## Verwendete Tools

- Fillout (Anmeldeformular und Bestätigungs-E-Mail)
- Make (Automatisierung)
- Google Sheets (Speicherung der Anmeldungen)
- Telegram Bot (Benachrichtigung)
