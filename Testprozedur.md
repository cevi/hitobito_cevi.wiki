# Testfälle

# Automatisierte Tests

Siehe https://github.com/patrickuhlmann/cevi-db-e2e

abos.spec.ts
  * Als AL: Abo erstellen und löschen
  * Als AL: Für ein Abo an- und abmelden

anlass.spec.ts
  * Als AL: Anlass erstellen und löschen

anlass-anmeldung.spec.ts
  * Als AL: Leiter zum Anlass hinzufügen

anlass-extern-anmeldung.spec.ts
  * Externe Anmeldung für einen Anlass

bestandesmeldung.spec.ts
  * Als Admin: Bestandesmeldung für existierendes Jahr erstellen schlägt fehl

kurs.spec.ts
  * Als Mio: Neuen Kurs erstellen

kurs-anmeldung.spec.ts
  * Als Mio: Einen Leiter für einen Kurs anmelden

kurs-extern-anmeldung.spec.ts
  * Externe Kursanameldung

ortsgruppe-aufbau.spec.ts
  * Als Admin: Neue Ortsgruppe inkl. Jungschar, Stufe, Verein und Vorstand erstellen

quick-search.spec.ts
  * Als Admin: Leiter aus Ortsgruppen sind auffindbar
  * Als Admin: Kinder aus Ortsgruppen sind nicht auffindbar

rechnungen.spec.ts
  * Als Admin: Können keine Rechnungen erstellt werden
  * Als Finanzverantwortlicher: Neue Rechnung erstellen und stornieren
  * Als Finanzverantwortlicher: Rechnung versenden

spenderschutz.spec.ts
  * Als Admin: Spender sind nicht sichtbar

# Manuelle Tests

## In Mailtrap prüfen

  * Versendete Rechnung ok?
  * Bestätigung für Externe Kursanmeldung erhalten?
  * Bestätigung für Externe Anlassnamledung erhalten?

## Cevi spezifisch

* [ ] Bestandesmeldung einfordern Cevi Schweiz
* [ ] Bestand melden als Ortsgruppe

## Wichtige Funktionen

personen-erfassung.spec.ts (WIP)
  * Kind erfassen
  * Leiter erfassen
  * Externe erfassen

* Anlässe
  * [ ] Für einen Anlass anmelden -> Anmeldebestätigung per Mailtrap.io erhalten
  * [ ] Via Elternzugang für einen Anlass anmelden
  * [ ] Von einem Anlass abmelden -> Abmeldebestätigung per Mailtrap.io erhalten

* Kurse
  * [ ] Neuen Kurs erstellen (externe Anmeldung aktivieren, Offen zur Anmeldung, automatische Zuteilung)
  * [ ] Für einen Kurs anmelden -> Anmeldebestätigung per Mailtrap.io erhalten
  * [ ] Via Elternzugang für einen Kurs anmelden -> Anmeldebestätigung per Mailtrap.io erhalten
  * [ ] Export Teilnehmerliste

* Ortsgruppen
  * [ ] Eltern als Verwalter für ein Kind erfassen = Elternzugang

* [ ] Schnellsuche 
  * [ ] Leiter in Ortsgruppe wird gefunden
  * [ ] Kind in Ortsgruppe wird nicht gefunden
  * [ ] Eltern/Externe in Ortsgruppe werden gefunden

* Sicherheit
  * [ ] Login senden -> Mail in Mailtrap.io erhalten
  * [ ] Passwort überschreiben - Mail in Mailtrap.io erhalten
  * [ ] Login sperren/Login entsperren -> Gibt keine Mails
  * [ ] Rollen die auf mich Zugriff haben auflisten

* API
  * [ ] Neuen API Key erstellen
  * [ ] [Swagger UI](https://cevi.puzzle.ch/api-docs/index.html)
  * [ ] /api/groups/{id} -> Eine Gruppe abrufen
  * [ ] /api/people/{id} Personen Detail
  * [ ] /api/event/{id} -> Einen Anlass abrufen

## Ausführungen

  * [Testrun für 01.10.2024](https://github.com/cevi/hitobito_cevi/issues/227)
  * [Testrun für 14.01.2025](https://github.com/cevi/hitobito_cevi/issues/234)
  * [Testrun für 04.11.2025](https://github.com/cevi/hitobito_cevi/issues/245)
  * [Testrun für 13.01.2026](https://github.com/cevi/hitobito_cevi/issues/246)

## Erfasste Issues

  * [Bestandesmeldungsperiode visuelle Bugs](https://github.com/hitobito/hitobito_cevi/issues/145)
  * [Zustimmung Datenschutzerklärung wird bei Validierungsfehler wieder zurückgesetzt](https://github.com/hitobito/hitobito/issues/2873)
  * [API Aufruf führt zu "internal server error" sofern man bereits angemeldet ist](https://github.com/hitobito/hitobito/issues/2890)
  * [Anmelden Button wird weiterhin angezeigt wenn man schon angemeldet ist](https://github.com/hitobito/hitobito/issues/2301) - Kandidat zum selber fixen
  * [Externe Anmeldung nicht intuitiv](https://github.com/hitobito/hitobito/issues/2735)
  * Mail gesendet am 01.11.2025 mit Nachfrage zum Verhalten des Profilbilds

Behoben:
  * [ABOS: An-/Abmelden führt zu Fehlermeldung E404](https://github.com/hitobito/hitobito/issues/2632)
  * [Anlass erstellen: Komisches Verhalten mit Pflichtfeld AHV-Nummer](https://github.com/hitobito/hitobito/issues/2876)
  * [Aktivierung von 2FA funktioniert nicht mit Leerzeichen im Code](https://github.com/hitobito/hitobito/issues/2874)