# Portfolio: KI-Automatisierung und Python

In diesem Repository liegen drei Projekte aus meiner Weiterbildung.

| Ordner | Inhalt |
|---|---|
| `ki-automatisierung` | No-Code-Automatisierung mit Fillout, Make, Google Sheets und Telegram |
| `python-labyrinth-spiel` | 2D-Spiel mit Python und Pygame (OOP) |
| `data-science-uebung` | Übungsaufgabe aus dem Kurs Data Science und Machine Learning |

---

## 1. KI-Automatisierung (Fillout → Make → Google Sheets → Telegram)

Dieses Projekt ist eine No-Code-Automatisierung. Ich habe es als
praktische Übung in einem 7-Tage-Webinar zur KI-Automatisierung
erstellt.

### Live-Demo

Die Fillout-Seite kann hier getestet werden:
https://forms.fillout.com/t/sp5VYuZ6MRus

Hinweis: Die Seite ist ein Beispiel (auf Englisch). Bitte nur
Testdaten eingeben.

### So funktioniert es

1. Eine Person trägt ihre Daten im Anmeldeformular von **Fillout** ein.
2. Die Person erhält eine Bestätigungs-E-Mail mit einem Dankeschön
   und dem Hinweis, dass ich mich innerhalb von 24 Stunden melde.
3. **Make** erkennt die neue Antwort automatisch.
4. Make speichert alle Angaben der Person in **Google Sheets**.
5. Ein **Telegram-Bot** schickt mir eine Nachricht mit dem Namen
   und der E-Mail-Adresse der Person.

### Screenshots

Die Seite besteht aus einem Teil. Hier sind beide Bildschirmfotos:

![Fillout, Teil 1](ki-automatisierung/fillout-1.png)
![Fillout, Teil 2](ki-automatisierung/fillout-2.png)

Make-Szenario:

![Make-Szenario](ki-automatisierung/make-szenario.png)

### Telegram-Benachrichtigung

Bei jeder neuen Anmeldung sendet der Bot automatisch eine Nachricht
an mich. Sie enthält nur den Namen und die E-Mail-Adresse der
angemeldeten Person. Alle weiteren Angaben stehen in Google Sheets.

![Telegram-Nachricht](ki-automatisierung/telegram-nachricht.png)

Der Text der Nachricht ist auf Ukrainisch, weil nur ich sie lese.

**Deutsche Übersetzung der Nachricht:**
> 🔥 Neue Therapie-Anmeldung: Test! 📧 E-Mail: Test

### Make-Blueprint

Die Datei `ki-automatisierung/integration-fillout-forms.json`
enthält den kompletten Ablauf des Make-Szenarios. Sie kann in Make
über „Import blueprint" geladen werden. Zugangsdaten sind entfernt.

Die Datei `ki-automatisierung/beispiel-anmeldungen.csv` enthält
Testdaten aus meinen eigenen Tests.

### Verwendete Tools

- Fillout (Anmeldeformular und Bestätigungs-E-Mail)
- Make (Automatisierung)
- Google Sheets (Speicherung der Anmeldungen)
- Telegram Bot (Benachrichtigung)

---

## 2. Python: Labyrinth-Spiel

Ein 2D-Spiel mit Pygame, das ich beim Lernen der objektorientierten
Programmierung (OOP) erstellt habe. Der Code liegt im Ordner
`python-labyrinth-spiel`.

### Spielidee

Der Held muss in jedem der fünf Level den Schatz erreichen. Berührt
er eine Wand oder einen Gegner, verliert er einen Lebenspunkt (HP)
und beginnt das Level von vorn. Ab Level 2 patrouillieren Gegner.
Im fünften Level wartet ein Boss, den man mit einem Schwert
besiegen kann.

### Steuerung

- W, A, S, D: Held bewegen
- Leertaste: Schwert werfen (nur im Boss-Level)

### Screenshot

![Labyrinth-Spiel](python-labyrinth-spiel/labyrinth-spiel.png)

### Was ich dabei gelernt habe

- Klassen und Vererbung (`GameSprite` als Basisklasse für `Player`,
  `Enemy`, `Sword` und `Boss`)
- Eine Spielschleife mit Pygame (Eingabe, Bewegung, Kollisionen)

### Starten

    pip install pygame
    python main.py

Die Bilddateien müssen im selben Ordner wie `main.py` liegen.

---

## 3. Data Science: Neuronales Netz mit TensorFlow

Im Ordner `data-science-uebung` liegt eine Übungsaufgabe aus meinem
Kurs „Python Data Science und Machine Learning" bei GoIT. Ich habe
bisher keine eigenen Data-Science-Projekte, sondern nur Übungen aus
dem Kurs gemacht.

**Aufgabe:** Ein vollständig verbundenes neuronales Netz (zwei
versteckte Schichten mit Sigmoid-Aktivierung, Softmax am Ausgang)
mit TensorFlow auf niedriger Ebene aufbauen und mit dem
MNIST-Datensatz (handgeschriebene Ziffern) trainieren.

**Was im Notebook gemacht wird:**

- Daten laden, normalisieren (Pixelwerte von 0 bis 1) und die
  28×28-Bilder in Vektoren umformen
- Eigene Netzwerk-Klassen, Verlustfunktion (Kreuzentropie) und
  Trainingsschleife
- Diagramme zu Verlust und Genauigkeit
- Auswertung mit Testdaten und Classification Report

**Verwendete Tools:** Python, Jupyter Notebook, TensorFlow, Keras,
NumPy, matplotlib, scikit-learn

Die Datei `mnist-neuronales-netz.ipynb` kann direkt auf GitHub
angesehen werden.
