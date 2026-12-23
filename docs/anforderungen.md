# Anforderungen: FM Scouting Analytics

## Ausgangslage
Der Sportdirektor trifft Kader- und Taktikentscheidungen bisher aus dem Bauch heraus. Die Daten liegen im Spielstand, sind aber über viele Ansichten verstreut und nicht vergleichbar aufbereitet.

## Nutzer
- Sportdirektor: Transfer- und Kaderplanung, vor jedem Transferfenster
- Trainer: Taktik und Aufstellung, nach jedem Spieltag

## Fachfragen
1. Welche Spieler passen am besten in unser System und in unser Budget?
2. Wie wirkt sich unsere Taktik auf die Ergebnisse aus?
3. Wie gut performen die Spieler in ihren jeweiligen Rollen?

## Kennzahlen
- Leistung pro 90 Minuten je Rolle (z. B. Tore, Vorlagen, Zweikampfquote, Durchschnittsnote)
- Perzentil eines Spielers gegenüber seiner Liga und Position
- Punkte und Torverhältnis pro Spiel je Taktik
- Preis-Leistung: Leistungsindex im Verhältnis zu Marktwert bzw. Gehalt

## Datenquellen
- Spielstand, ausgelesen mit fmsave (Spieler, Attribute, Vereine, Spiele, Statistiken)
- Eigenes Spielprotokoll match_log.csv (Taktik pro Spiel)

## Nicht im Umfang
- Echte Fußballdaten und Live-Daten während des Spiels
- Automatische Transfers oder Eingriffe in den Spielstand
- Veröffentlichung von Rohdaten aus dem Spiel

## Erfolgskriterien
- Jede Fachfrage wird auf einer Berichtsseite beantwortet.
- Die Datenstrecke läuft reproduzierbar von einem neuen Spielstand bis zum Bericht.
- Datenqualität ist durch Tests abgesichert (keine Duplikate, keine negativen Minuten).
