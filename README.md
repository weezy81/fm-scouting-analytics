# FM Scouting Analytics

## Ziel
Ich baue ein Tool das den Sportdirektor unterstützen soll und Daten aus dem Football Manager anlysiert und aufbereitet.

## Fachfrage
Der Sportdirektor möchte wissen, welche Spieler am besten zu einem System passen, wie die Performance der Taktik ausschaut und wie die Spieler in ihren jeweiligen Rollen performen.

## Architektur
(Eine Zeile: Quelle → Python → Fabric Lakehouse → Power BI)
Fmsave -> csv -> python -> fabric lake house -> power bi

## Datenquelle
Die Daten werden von fmsave + fmlens gezogen

## Status
(Woche 1 von 6)