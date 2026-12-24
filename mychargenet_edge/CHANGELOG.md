# Änderungsprotokoll

## 0.7.1

- Behoben: Ein Ladestand, der längere Zeit gleich bleibt (zum Beispiel bei leerem Speicher), wird weiter übertragen, solange die Integration ihn laufend meldet.
- Einstellungen, Geräteidentität und Kopplung bleiben beim Update erhalten.

## 0.7.0

- Neu: Ladestand des Speichers in Prozent (`battery_soc_entity`).
- Neu: Richtung der Speicherleistung (`battery_direction`), damit Laden und Entladen richtig angezeigt werden.
- Neu: optionales Geräte-Lebenszeichen (`heartbeat_entity`). Es bleibt leer, solange es nicht ausgewählt wird.
- Namen und kurze Hilfetexte für alle Einstellungen auf Deutsch und Englisch.
- Bestehende Einstellungen, Geräteidentität und Kopplung bleiben beim Update erhalten.

## 0.4.0

- Überträgt Feldqualität und HA-Sensorzuordnung für die getrennte Zählerquellenfreigabe im Portal.
- Regelfelder benötigen sensor.*; ungültige Zuordnungen stoppen den HA-Messwertversand mit einem verständlichen Hinweis.
- Updates behalten die Geräteidentität. Sensorbestätigung, Zählerfreigabe und Automatik bleiben eigene Schritte im Portal.

## 0.2.6

- Die App wird nach dem erfolgreichen Pilotbetrieb als stabil geführt.
- Das mychargenet-Icon besitzt transparente Ecken ohne weißen Rand.

## 0.2.5-pilot

- Das offizielle blaue mychargenet-App-Icon wird jetzt auch im
  Home-Assistant-App-Store und in der App-Detailansicht verwendet.

## 0.2.4-pilot

- Ein älterer, unveränderter Phasenwert macht die frische Haus- oder
  Netzmessung nicht mehr künstlich veraltet.
- Die Aktualität des Datensatzes richtet sich nach der primären Messgröße;
  Phasenwerte bleiben klar getrennte Zusatzdaten.

## 0.2.3-pilot

- Unveränderte Phasenwerte bleiben bis zu 30 Minuten nutzbar, wenn Home
  Assistant ihren Zeitstempel nicht erneuert.
- Der zentrale Haus- oder Netzmesswert bleibt weiterhin auf maximal 120
  Sekunden begrenzt.
- Die getrennte Frist ist in den App-Einstellungen konfigurierbar.

## 0.2.2-pilot

- Öffentlicher Home-Assistant-Installations- und Updatekanal.
- Haus-, Netz-, PV- und Batterieleistung.
- Leistung, Spannung und Strom je Phase.
- Stabile Sicherheitskennung: optionale Diagnosewerte und App-Updates erfordern
  keine erneute Zähler-Inbetriebnahme.
- Standortgebundene Einmalkopplung mit mychargenet.
