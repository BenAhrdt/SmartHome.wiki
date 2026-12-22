# Licht - Bereichssynchronisierung

Dieser Home-Assistant-Blueprint synchronisiert ein Quelllicht mit allen
Licht-Entitäten eines Zielbereichs. Er ist für ein Masterlicht gedacht, das
beispielsweise aus ioBroker, Matter oder einer anderen Integration nach Home
Assistant gebridged wurde.

Über das Quelllicht werden folgende Zustände weitergegeben:

- Ein- und Ausschalten
- Helligkeit
- Farbtemperatur (Kelvin; ältere Attribute in Mired werden umgerechnet)

Der Blueprint eignet sich besonders dann, wenn eine einzelne Entität als
Bedienoberfläche oder Master für mehrere Lampen in einem Raum dienen soll.

## Blueprint importieren

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBenAhrdt%2FSmartHome%2Fmain%2FHome%2520Assistant%2FBlueprints%2FLicht-Bereichssynchronisierung%2FLicht-Bereichssynchronisierung.yaml)

Alternativ kann die YAML-Datei manuell aus dem Repository übernommen werden:

- [Blueprint auf GitHub öffnen](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Blueprints/Licht-Bereichssynchronisierung/Licht-Bereichssynchronisierung.yaml)
- [Blueprint als Raw-YAML](https://raw.githubusercontent.com/BenAhrdt/SmartHome/main/Home%20Assistant/Blueprints/Licht-Bereichssynchronisierung/Licht-Bereichssynchronisierung.yaml)

Nach dem Import wird aus dem Blueprint eine normale Home-Assistant-Automation
erstellt. Der Blueprint selbst enthält keine konkrete Entity-ID. Quelllicht
und Zielbereich werden erst bei dieser Automation ausgewählt.

## Voraussetzungen

- Home Assistant muss die Quellentität als `light.*` bereitstellen.
- Der Zielraum muss als Home-Assistant-Bereich angelegt sein.
- Die zu synchronisierenden Lampen müssen diesem Bereich zugeordnet sein.
- Für Helligkeit und Farbtemperatur müssen Quell- und Ziellicht die jeweiligen
  Funktionen unterstützen.

Eine reine `switch.*`-Entität reicht nur für Ein/Aus. Sie besitzt keine
Lichtattribute wie `brightness` oder `color_temp_kelvin` und kann diese daher
nicht als Masterwerte liefern.

## Automation anlegen

1. Den Importbutton oben verwenden oder den Blueprint in Home Assistant
   importieren.
2. Unter **Einstellungen -> Automationen & Szenen -> Automationen** eine neue
   Automation aus **Licht - Bereichssynchronisierung** erstellen.
3. Als **Quelllicht** die Master-Entität auswählen, zum Beispiel:
   `light.treppenhausbeleuchtung_treppenhausbeleuchtung`.
4. Als **Zielbereich** den Raum auswählen, zum Beispiel `Treppenhaus`.
5. Die Automation speichern und aktivieren.

Die Entity-ID wird nur in der erzeugten Automation gespeichert. Sie muss nicht
in der Blueprint-Datei geändert werden.

## Verhalten im Detail

### Quelllicht wird ausgeschaltet

Wenn das Quelllicht auf `off` wechselt, ruft die Automation `light.turn_off`
für alle Lichter des Zielbereichs auf.

### Quelllicht wird eingeschaltet

Wenn das Quelllicht auf `on` wechselt, wird `light.turn_on` für den Zielbereich
aufgerufen. Falls vorhanden, werden dabei Helligkeit und Farbtemperatur des
Quelllichts übertragen.

### Helligkeit oder Farbtemperatur ändern

Der State-Trigger ist absichtlich ohne `from` und `to` definiert. Dadurch löst
die Automation nicht nur bei `on`/`off`, sondern auch bei reinen Änderungen von
Attributen wie `brightness` oder `color_temp_kelvin` aus.

Bei schnellen Änderungen wird mit `mode: restart` die laufende Ausführung
abgebrochen und der zuletzt gemeldete Wert verwendet. Das ist insbesondere beim
Verschieben eines Helligkeits- oder Farbtemperaturreglers sinnvoll.

### Unterschiedliche Fähigkeiten der Lampen

Nicht jede Lampe muss alle Eigenschaften unterstützen. Eine reine Ein/Aus-
Lampe kann trotzdem Bestandteil des Zielbereichs sein. Home Assistant wendet
nur die Eigenschaften an, die die jeweilige Lampe unterstützt. Für eine
einheitliche Farbtemperatur sollten die Lampen jedoch kompatible
Farbtemperaturbereiche besitzen.

## Zusammenspiel mit der Flurbeleuchtung

Die bestehende Automation [Flurbeleuchtung](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Blueprints/Flurbeleuchtung/Flurbeleuchtung.yaml)
kann weiterhin den Bereich `Treppenhaus` schalten. Der
Bereichssynchronisierungs-Blueprint ist eine zusätzliche Ebene:

- Die Flurbeleuchtung schaltet den Bereich abhängig von Bewegung, Helligkeit
  und Zeit.
- Das Quelllicht liefert die gemeinsamen Helligkeits- und
  Farbtemperaturwerte.
- Die Bereichssynchronisierung verteilt Änderungen des Quelllichts auf die
  Lampen im Bereich.

Wenn die Flurbeleuchtung auch das Quelllicht einschalten und ausschalten soll,
muss das Quelllicht selbst dem von der Flurbeleuchtung verwendeten Bereich
zugeordnet sein. Ist es einem anderen Bereich zugeordnet, schaltet die
Flurbeleuchtung es nicht automatisch mit.

## Rückkopplungsschutz

Das Quelllicht wird bei allen Zielaktionen ausdrücklich ausgeschlossen. Das
ist wichtig, wenn das Quelllicht selbst dem Zielbereich `Treppenhaus`
zugeordnet ist. Die Automation verteilt dann Werte an die anderen Lichter,
verändert aber nicht erneut ihr eigenes Quelllicht.

## Prüfen und testen

### Entity-ID und Attribute kontrollieren

Unter **Entwicklerwerkzeuge -> Zustände** die Quellentität öffnen. Erwartet
werden:

- Zustand `on` oder `off`
- `brightness` für die Helligkeit, falls dimmbar
- `color_temp_kelvin` für die Farbtemperatur
- bei älteren Entitäten eventuell `color_temp`

Wenn die Entität dort als `switch.*` erscheint, muss zuerst eine geeignete
`light.*`-Entität aus der Bridge bereitgestellt werden.

### Zielbereich kontrollieren

In den Bereichseinstellungen prüfen, ob alle gewünschten Lampen dem Bereich
zugeordnet sind. Eine Lampe in einem anderen Bereich wird durch den
Bereichszielwert nicht erreicht.

### Funktionstest

1. Quelllicht einschalten.
2. Prüfen, ob die Lampen im Zielbereich einschalten.
3. Helligkeit des Quelllichts verändern.
4. Farbtemperatur verändern.
5. Quelllicht ausschalten.

Bei Problemen die Automation öffnen und unter **Ablaufverfolgungen** prüfen,
ob sie ausgelöst wurde und welchen Zustand beziehungsweise welche Attribute
Home Assistant beim Auslösen gesehen hat.

## Fehlerbehebung

### Die Automation reagiert gar nicht

- Prüfen, ob die Automation aktiviert ist.
- Prüfen, ob als Quelllicht wirklich eine `light.*`-Entität ausgewählt ist.
- Prüfen, ob die Entity-ID noch stimmt und nicht `unavailable` ist.
- Einen echten Zustands- oder Attributwechsel auslösen; das Speichern der
  Automation allein startet keine Synchronisierung.

### Ein/Aus funktioniert, aber die Helligkeit nicht

- Prüfen, ob das Quelllicht ein `brightness`-Attribut besitzt.
- Prüfen, ob die Ziellichter dimmbar sind.
- Bei Gruppen- oder Bridge-Entitäten kontrollieren, ob die Helligkeit an der
  `light.*`-Entität und nicht nur an einer separaten Sensor-Entität anliegt.

### Die Farbtemperatur wird nicht übernommen

- Prüfen, ob das Quelllicht `color_temp_kelvin` oder `color_temp` meldet.
- Prüfen, ob die Ziellichter Farbtemperatur unterstützen.
- Prüfen, ob der Wert innerhalb des von den Ziellichtern unterstützten
  Bereichs liegt.

### Das Quelllicht wird nicht von der Flurbeleuchtung geschaltet

Das Quelllicht liegt dann wahrscheinlich nicht im von der Flurbeleuchtung
verwendeten Zielbereich. Entweder wird es diesem Bereich zugeordnet oder die
Flurbeleuchtung muss um ein separates Ziellicht ergänzt werden.

## Technische Referenz

- [Blueprint-Datei im Repository](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Blueprints/Licht-Bereichssynchronisierung/Licht-Bereichssynchronisierung.yaml)
- [Home Assistant: State-Trigger](https://www.home-assistant.io/triggers/state/)
- [Home Assistant: Automation-Ziele](https://www.home-assistant.io/docs/automation/targets/)
- [Home Assistant: `light.turn_on`](https://www.home-assistant.io/actions/light.turn_on/)

## Änderungsverlauf

- **2026-12-22:** Erste vollständige Dokumentation des Blueprints.
