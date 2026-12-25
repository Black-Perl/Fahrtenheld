# Fahrtenheld – Benutzerhandbuch (Deutsch)

Dieses Handbuch ist für die Veröffentlichung im GitHub-Repository vorgesehen. Bitte übernehmen Sie den gesamten Inhalt unterhalb dieses Abschnitts als Datei `docs/HANDBUCH_DE.md` ins Repository `Black-Perl/Fahrtenheld` und verlinken Sie es in der README (neben der englischen Fassung `docs/MANUAL_EN.md`). GitHub rendert die Warnbox automatisch als umrandeten Kasten mit Ausrufezeichen.

---

# Fahrtenheld – Benutzerhandbuch

Fahrtenheld ist ein elektronisches Fahrtenbuch für Selbstständige. Alle Daten bleiben auf Ihrem Gerät; die App benötigt kein Konto und baut selbst keine Netzwerkverbindung auf. Die englische Fassung dieses Handbuchs finden Sie unter `docs/MANUAL_EN.md`.

## Vor der ersten Nutzung – bitte lesen

> [!WARNING]
> **Wichtiger Hinweis zur Fahrterfassung**
>
> Der sicherste Weg zur Erfassung der Fahrten ist ein manueller Start und manueller Stopp. Sobald die App gestartet ist (auch wenn sie im Hintergrund läuft), funktioniert aber auch die automatische Erfassung von Fahrten. Wird die App im Hintergrund allerdings nicht beendet, würden auch Busfahrten oder Fahrten als Beifahrer automatisch gewertet werden.

Empfehlung: Lassen Sie die automatische Erkennung nur laufen, solange Sie selbst mit dem Firmenwagen oder Ihrem eigenen Fahrzeug unterwegs sind. Als Mitfahrer, bei Mitfahrgelegenheiten oder in öffentlichen Verkehrsmitteln beenden Sie die Aufzeichnung vorher, oder stornieren Sie die versehentlich erfasste Fahrt anschließend im Editor (siehe Abschnitt „Fahrten stornieren“). Derselbe Hinweis erscheint beim App-Start als Dialog und kann dort über das Kästchen „Beim Start anzeigen“ ein- und ausgeschaltet werden; nach dem Ausschalten erscheint er nur noch jeweils einmal nach der Installation einer neuen App-Version.

## 1. Ersteinrichtung

1. Legen Sie unter „Fahrzeuge“ Ihr Fahrzeug mit dem aktuellen Tachostand an.
2. Erteilen Sie die angebotenen Berechtigungen (genauer Standort, Aktivitätserkennung, Benachrichtigungen) und die Akku-Ausnahme für eine zuverlässige Aufzeichnung.
3. Die „Einrichtungsprüfung“ in den Einstellungen zeigt jederzeit, welche Punkte noch fehlen; Fehlendes lässt sich dort direkt nachholen.

## 2. Fahrten erfassen

### Manuell (empfohlen)

Tippen Sie auf der Startseite auf die Schaltfläche, um die Aufzeichnung mit dem gewählten Fahrzeug zu starten. Das Statusfenster zeigt Dauer und Strecke live; dort beenden Sie die Fahrt mit „Stopp“. Die Aufzeichnung läuft auch im Hintergrund weiter, bis Sie sie beenden.

### Automatisch

Sobald die App läuft (auch im Hintergrund), erkennt sie Fahrzeugbewegungen automatisch und beginnt selbstständig mit der Aufzeichnung. Stehen im Stau beendet die Fahrt nicht (sieben Minuten Nachlaufzeit). Nach dem Aussteigen endet die Fahrt automatisch, sobald das Zufußgehen erkannt ist (in der Regel nach zwei Minuten). Ein manueller Stopp ist jederzeit möglich.

### Mitfahrten und öffentliche Verkehrsmittel

Läuft die automatische Erkennung, während Sie als Beifahrer, in einem Bus oder in anderen Verkehrsmitteln unterwegs sind, erfasst die App auch diese Bewegungen als Fahrt (siehe Hinweiskasten oben). Beenden Sie die Aufzeichnung vor solchen Fahrten oder stornieren Sie die Fahrt anschließend.

## 3. Fahrten klassifizieren und bearbeiten

- Wischen Sie in der Liste nach rechts, um eine Fahrt als privat zu klassifizieren; die Schnellklicks auf dem Listeneintrag klassifizieren privat und W-B direkt.
- Wischen Sie nach links, um den Pflichtangaben-Editor zu öffnen. Für Geschäftsfahrten sind Ziel, konkreter Zweck und Geschäftspartner Pflichtangaben.
- Der Editor bietet Vorlagen, eine Schnellwahl des Ziels aus den in den Einstellungen hinterlegten Adressen (Wohnung, Betriebsstätte) und schlägt die Zieladresse automatisch aus den GPS-Daten vor (editierbar; im Emulator oder ohne Google-Play-Dienste meist nicht verfügbar).
- Ohne Aufzeichnung erfassen Sie Fahrten vollständig manuell über den Menüpunkt „Fahrt manuell erfassen“ (Datum, Start- und Endzeit, Kilometer, optional Tachostand). Manuell angelegte Fahrten werden im Protokell als solche gekennzeichnet.

## 4. Fahrten stornieren

Fehlstarts und versehentlich erfasste Fahrten (etwa eine Mitfahrt) stornieren Sie im Editor über „Fahrt stornieren“; das ist sowohl vor als auch nach der Klassifizierung möglich. Stornierte Fahrten werden nicht gelöscht: Sie bleiben mit Protokolleintrag im Fahrtenbuch sichtbar, zählen aber nicht mehr zu Statistik und Export. Eine Reaktivierung ist nicht vorgesehen; jede Änderung wird revisionssicher protokolliert.

## 5. Fahrzeuge und Kosten

Für jedes Fahrzeug führen Fahrtenheld den Tachostand fort; die Kalibrierung korrigiert Abweichungen. Kosten (Kraftstoff, Versicherung, Wartung, Sonstiges) erfassen Sie je Fahrzeug, Versicherungsbeiträge wahlweise als Monats-, Quartals- oder Jahresbeitrag. Aus den Kosten und den gefahrenen Kilometern berechnet die App einen Kilometersatz.

## 6. Statistik

Die Statistik zeigt Wochen-, Monats- und Jahresauswertungen mit Kilometern je Kategorie, Geschäftsanteil, Kosten, Kilometersatz und Steuerwert des privaten Anteils. Stornierte Fahrten fließen nicht ein.

## 7. Datensicherung und Export

- Automatische tägliche Vollsiicherung der Datenbank je Geschäftsjahr in den App-Ordner; nichts wird überschrieben. Export und Import der Datenbank sowie eine Sofortsicherung finden Sie in den Einstellungen.
- Exporte als PDF (für das Finanzamt), als CSV-Fahrtenbuch und als vereinfachter DATEV-Export; alle Exporte entstehen vollständig auf dem Gerät.

## 8. Jahreswechsel-Assistent

Vor dem neuen Kalenderjahr vergleicht der Assistent die 1-Prozent-Regelung mit der Fahrtenbuchmethode und empfiehlt eine Methode. Die Wahl gilt für das gesamte Jahr und muss vor Jahresbeginn getroffen werden.

## 9. Einstellungen

Sprache (Deutsch oder Englisch), feste Adressen für die Ziel-Schnellwahl, Datensicherung, Exporte, Einrichtungsprüfung, Akku-Assistenz, Jahreswechsel-Assistent sowie die Buttons „Support“ und „Handbuch“. Über den Support-Button können Sie den Anbieter kontaktieren: Er öffnet die GitHub-Seiten der App, auf denen Sie ein Issue (etwa einen Fehlerbericht) oder einen Pull Request anlegen können. Der Handbuch-Button öffnet das GitHub-Repository mit diesem Handbuch.

## 10. Lizenz, Testphase und Abo

Die App ist 14 Tage voll funktionsfähig (Testphase). Danach erfordern neue Aufzeichnungen, das manuelle Erfassen und weitere Fahrzeuge ein Jahres-Abo; bestehende Daten bleiben ohne Abo jederzeit einsehbar und exportierbar. Käufe lassen sich über „Käufe wiederherstellen“ erneut aktivieren; die Abo-Verwaltung erfolgt über Google Play.

## 11. Datenschutz

Alle Fahrten, Kosten und Einstellungen liegen ausschließlich lokal in einer SQLite-Datenbank auf Ihrem Gerät. Die App enthält keine Werbung und keine Analyse-SDKs und bietet keine Konten. Einzige Ausnahme: Bei der automatischen Zieladressermittlung übergibt der Geocoder-Systemdienst Ihres Geräts die Koordinaten des Fahrtziels an einen Google-Dienst, sofern Google-Play-Dienste vorhanden sind; das Ergebnis ist ein editierbarer Vorschlag. Details regelt die Datenschutzerklärung.