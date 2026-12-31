![VoltPilot](bilder/titel.png)

# VoltPilot

**Deutsch** · [English](README.en.md)

Entwickelt von [ossilampe](https://github.com/ossilampe).

*Bis Dezember 2026 hieß die App „Copilot for Victron“.*

Deine Victron-Anlage auf dem Handy und in **Android Auto**: Solar, Akku, Netz und Verbrauch auf einen Blick, zu Hause, im Wohnmobil und auf dem Boot. Kostenlos und ohne Werbung.

> [!NOTE]
> **Tester gesucht!** Die App ist noch nicht im Play Store. Wie du mitmachen kannst, steht unter [Tester werden](#tester-werden).

| Übersicht | Einzelwerte | Favoriten | Helles Design |
|:---:|:---:|:---:|:---:|
| ![Übersicht mit Tagesertrag](bilder/de-tag.png) | ![Temperaturen und Akku](bilder/de-unten.png) | ![Favoriten schalten](bilder/de-favoriten.png) | ![Übersicht im hellen Design](bilder/hell.png) |

Alle Bilder zeigen erfundene Demo-Werte.

## Was die App kann

- **Live-Werte:** Leistung von Solar, Akku, Netz und Verbrauch, dazu Ladestand, Spannung, Strom und Temperatur des Akkus
- **Energie:** Ertrag, Verbrauch, Netzbezug und Einspeisung für Tag, Woche, Monat und Jahr
- **Temperaturen:** Fühler, die an deinem GX-Gerät angemeldet sind
- **Favoriten schalten:** Schalter am GX-Gerät, zum Beispiel ein Shelly für Licht, Pumpe oder Garagentor
- **Schutz vor Versehen:** auf Wunsch mit Rückfrage und am Handy zusätzlich mit Fingerabdruck oder PIN
- **Android Auto:** große Kacheln, die du selbst auswählst
- **Sprachen:** Deutsch, Englisch, Französisch, Italienisch, Niederländisch, Schwedisch, Spanisch, Türkisch
- **Design:** hell, dunkel oder wie das Gerät

## Im Auto

![Startseite in Android Auto](bilder/auto.png)

*Aufnahme aus dem Android-Auto-Simulator, Werte durch Demo-Werte ersetzt.*

Unter „Schalter“ findest du deine Favoriten. Eingerichtet wird die App nur am Handy, am besten im Stand. Wie viele Kacheln auf die Startseite passen, bestimmt das Auto, meist sind es sechs.

## Was du brauchst

- ein Handy mit **Android 8 oder neuer**
- ein **GX-Gerät** (zum Beispiel Cerbo GX), das mit dem Internet und dem [VRM-Portal](https://vrm.victronenergy.com) verbunden ist
- einen kostenlosen **VRM-Zugangstoken**
- für die Anzeige im Auto: **Android Auto**

Keine Anlage zur Hand? Mit **„Demo ausprobieren“** kannst du dir alles mit erfundenen Werten ansehen, ganz ohne Konto.

## Einrichten

### 1. Zugangstoken erstellen

Der Token ist ein Schlüssel, mit dem die App deine Anlage lesen darf. Dein VRM-Passwort braucht sie nicht.

1. Melde dich im [VRM-Portal](https://vrm.victronenergy.com) an.
2. Öffne die Einstellungen und dort **Integrationen → Zugangstoken**.
3. Lege einen neuen Token an, zum Beispiel mit dem Namen „Handy“.
4. Kopiere ihn sofort. Geht er verloren, erstellst du einfach einen neuen.

### 2. App verbinden

1. Trage in der App die E-Mail-Adresse deines VRM-Kontos ein.
2. Füge den Token ein und tippe auf **Verbinden**.
3. Hast du mehrere Anlagen, wähle die richtige aus.

### 3. Favoriten anlegen

1. Aktiviere den Shelly am GX-Gerät unter **Einstellungen → Integrationen → Shelly-Geräte**.
2. Stelle den VRM-Zugriff am GX-Gerät auf vollen Zugriff, sonst kann die App nur anzeigen und nicht schalten.
3. Öffne in der App **Favoriten** und tippe beim gewünschten Schalter auf **Hinzufügen**.

> [!WARNING]
> Für Tore und Türen: Wähle „Taster (kurzer Impuls)“ und stelle im Shelly zusätzlich „Auto-Aus“ ein. Schalte nur, wenn du das Tor sehen kannst. Die App bestätigt, dass das GX-Gerät geschaltet hat. Ob sich das Tor wirklich bewegt hat, kann sie nicht erkennen.

## Hilfe bei Problemen

| Problem | Das hilft |
|---|---|
| VRM lehnt die Anmeldung ab | E-Mail-Adresse prüfen oder einen neuen Token erstellen |
| Werte sind veraltet | Prüfen, ob Handy und GX-Gerät online sind |
| Kein Fühler erkannt | Stecker des Temperaturfühlers am GX-Gerät prüfen |
| Kein Schalter zu sehen | Shelly am GX-Gerät aktivieren, siehe oben |
| Tageswerte hinken etwas nach | Normal, VRM speichert sie nicht jede Sekunde |

## Deine Daten

- Die App spricht verschlüsselt und direkt mit den Servern von Victron Energy.
- Der Entwickler erhält über die App keine Daten von dir. Es gibt keinen eigenen Server, keine Werbung und keine Auswertung deines Verhaltens.
- Der Zugangstoken liegt verschlüsselt auf deinem Handy. Gib ihn niemandem und schreibe ihn auch nicht in eine Fehlermeldung.
- Handy verloren? Lösche den Token im VRM-Portal, dann ist der Zugriff gesperrt.

Ausführlich steht das in der [Datenschutzerklärung](https://ossilampe.github.io/copilot-for-victron/datenschutz.html#de).

## Tester werden

Bevor die App in den Play Store darf, verlangt Google einen Test mit mindestens 12 Personen über 14 Tage.

1. Schreib eine E-Mail an **copilotforvictron@gmail.com** und nenne die Google-Adresse, mit der du im Play Store angemeldet bist. Sie wird nur verwendet, um dich für den Test freizuschalten.
2. Sobald der Test startet, bekommst du den Link.
3. Melde dich darüber als Tester an, lade die App und bleib bitte **mindestens 14 Tage** dabei.
4. Schreib, was dir gefällt, was fehlt und was nicht funktioniert.

Besonders hilfreich sind Tester mit Android Auto und Muttersprachler für Französisch, Italienisch, Niederländisch, Schwedisch, Spanisch und Türkisch.

## Rechtliches

Dies ist eine private, **inoffizielle** App. Sie stammt nicht von Victron Energy und steht in keiner Verbindung zu Victron Energy. „Victron“ ist eine Marke ihres jeweiligen Inhabers, ebenso „Android Auto“, „Google Play“ und „Shelly“.

Hier findest du die Dokumentation. Der Quellcode der App ist nicht enthalten.
