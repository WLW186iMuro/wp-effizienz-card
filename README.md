# WP Effizienz-Rechner & JAZ – Buderus WLW186i für Home Assistant

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=WLW186iMuro&repository=wp-effizienz-card&category=plugin)

Zwei Dashboard-Karten für die Luft-Wasser-Wärmepumpe **Buderus Logatherm WLW186i** (Bosch-Schwestermodell: Compress 5800i/6800i AW), ausgelesen über [EMS-ESP](https://emsesp.org).

> Der Effizienz-Rechner basiert auf dem Simulator von **Matthias Röckl** ([bosch-buderus-wp.github.io](https://bosch-buderus-wp.github.io/)). Er wurde für Home Assistant angepasst und erweitert (Live-Werte aus EMS-ESP, Wärmeabgabe der Fußbodenheizung, Takten unter der Mindestleistung) und wird mit seiner Erlaubnis unter seiner MIT-Lizenz verwendet. Danke dafür.

| Karte | Typ | Zweck |
|---|---|---|
| Effizienz-Rechner | `custom:wp-simulator-card` | Heizkurve, Heizlast und COP durchrechnen. Regler verschieben und sofort sehen, wie sich Vorlauf, Spreizung, Pumpendruck, COP und Stromverbrauch pro Tag ändern. |
| JAZ & SCOP | `custom:wp-jaz-card` | Jahresarbeitszahl und Monatsarbeitszahlen aus der Langzeitstatistik, Vergleich mit dem SCOP laut Datenblatt. |

![Effizienz-Rechner](docs/simulator.png)

![JAZ & SCOP](docs/jaz.png)

## Installation

1. Auf **Open in HACS** klicken. Alternativ: HACS → ⋮ → *Benutzerdefinierte Repositories* → diese Repository-URL, Kategorie **Dashboard**.
2. **Herunterladen**. HACS trägt die Ressource selbst ein und hält sie aktuell.
3. Browser-Cache leeren (Strg+F5), dann stehen beide Karten in der Kartenauswahl.

Dashboards im YAML-Modus: Ressource `/hacsfiles/wp-effizienz-card/wp-effizienz-card.js` als *JavaScript-Modul* von Hand eintragen.

## Dashboard anlegen

Fertige Konfiguration mit beiden Ansichten zum Einfügen: [`examples/dashboard.yaml`](examples/dashboard.yaml). Beide Ansichten als Typ **Panel**.

**Vor dem ersten Einsatz die Anlagenwerte setzen.** Die eingebauten Werte stammen von einer Beispielanlage (WLW186i-7 AR mit TP70 und Fußbodenheizung):

```yaml
type: custom:wp-simulator-card
defaults:
  nat: -10      # Normaußentemperatur des Standorts
  loadKw: 5.0   # Gebäudeheizlast bei NAT in kW (aus der Heizlastberechnung)
  limit: 15     # Heizgrenze
  ti: 21        # gewünschte Raumtemperatur
```

**Heizkörper oder gemischte Anlage:** Standard ist Fußbodenheizung. Mit `emitter` stellst du die Wärmeabgabe der Heizflächen ein (sie bestimmt, wie hoch der Vorlauf für die Heizlast sein muss und ob die Heizlast gedeckt ist):

```yaml
type: custom:wp-simulator-card
emitter: radiator   # floor (Standard, Exponent 1,1) | mixed (1,2) | radiator (1,3)
# emitter_exponent: 1.25   # optional: eigener Exponent statt emitter
defaults:
  spread: 7         # Heizkörper laufen meist mit größerer Spreizung (K)
```

Bei hohen Vorlauftemperaturen zusätzlich den Regler „Zusätzlicher COP-Abfall über 35 °C“ nutzen (siehe unten). Die COP-Berechnung selbst hängt nur vom Vorlauf ab, nicht von der Art der Heizflächen.

**Gemessener Bezugspunkt der Heizflächen (optional):** Ohne Angabe legt der Rechner die Heizflächen so fest, dass der eingestellte Vorlauf bei NAT die Heizlast genau deckt. Bei NAT steht dann immer „benötigt = eingestellt“, eine Reserve oder ein Mangel ist dort nicht zu sehen. Mit `bezugspunkt` werden die Heizflächen an einem echten Betriebspunkt deiner Anlage festgelegt, z. B. dem Mittel über ein paar gleichmäßige Heiztage:

```yaml
type: custom:wp-simulator-card
bezugspunkt:
  q: 1.68    # abgegebene Wärme Heizen in kW (Tageswärme ÷ 24)
  vl: 27.6   # Vorlauf-Soll im Zeitraum in °C (der Soll, nicht der Vorlauf hinter dem Puffer – so ist der Pufferverlust mit drin)
  ti: 22.1   # mittlere Raumtemperatur im Zeitraum in °C
  ta: 3.8    # mittlere Außentemperatur, nur zur Anzeige
```

Der benötigte Vorlauf hängt dann nicht mehr von der eingestellten Heizkurve ab. Liegt „Vorlauf eingestellt“ bei NAT über „Vorlauf benötigt“, hat die Kurve Reserve.

Die Einstellungen der Wärmepumpe (Fußpunkt, Auslegungstemperatur, Raumsoll, Spreizung, Pumpendruck usw.) holt die Schaltfläche **Aus EMS-ESP laden** direkt aus der Anlage. Ebenso übernimmt die Karte die gedämpfte Außentemperatur live.

### Live-Werte und Bedienung

- Regler, deren Wert gerade dem Wert aus EMS-ESP entspricht, tragen ein blaues **EMS**. Verschiebst du einen Regler, verschwindet die Kennzeichnung.
- Die **Mindestmodulation von PC0** lernt die Karte im Heizbetrieb aus der Live-Modulation. Wie die Wärmepumpe richtet sie sich dabei nach der echten Lufttemperatur an der Außeneinheit (TL2): unter 4 °C in den Regler „unter 5 °C“, ab 5 °C in den Regler „ab 5 °C“, dazwischen wird nichts gelernt. Steht die Außentemperatur auf dem Live-Wert, verwendet die Rechnung den Regler nach TL2. Verschiebst du die Außentemperatur von Hand, gilt die 5-°C-Grenze am Regler.
- **Standardwerte** setzt alle Regler zurück, die Live-Übernahme von Außentemperatur und PC0-Modulation bleibt dabei an. **Als Standard speichern** legt die aktuellen Reglerstellungen als eigene Standardwerte ab.
- Ab 1300 px Fensterbreite zeigt die Karte alles auf einer Seite in drei Spalten (Regler, Diagramm mit Anlagenschema, Effizienz). Diagramm und Schema passen sich an die Fenstergröße an. Die Ansicht dafür als Typ **Panel** anlegen. Auf schmalen Bildschirmen stehen die Bereiche untereinander.

## Voraussetzungen

- Home Assistant mit EMS-ESP (MQTT-Discovery) und den Standardnamen `sensor.boiler_…`, `sensor.thermostat_…`, `number.thermostat_…`
- Das Rechenmodell kennt die Außeneinheiten **4, 5, 7, 10 und 12 kW** (WLW176i/186i AR, Inneneinheit TP70, Fußbodenheizung). Die Größe wählst du im Rechner unter „Außeneinheit“ oder per `defaults: { model: "10 kW" }`. **Nur das 7-kW-Profil ist an einer echten Anlage geprüft.** Die anderen Größen sind aus den Datenblattwerten der Buderus-Planungsunterlage (Tabelle 8.3.1) abgeleitet; Abweichung der Modell-COPs vom Datenblatt meist unter 5 %, an einzelnen Prüfpunkten bis etwa 9 %. Die Punkte bei −20, −15, +15 und +20 °C sowie die Mindestleistungen sind aus Bild 9 der Unterlage abgelesen (etwa ±0,1 kW). Beim 7-kW-Profil ist die Mindestleistung von −4 bis +14 °C an der Anlage gemessen (kleinste Kompressordrehzahl, Vorlauf ca. 27,5 °C): Die WP fährt unter 0 °C Lufttemperatur nicht unter ca. 25 % Drehzahl, von 0 bis 4 °C nicht unter 20 %, ab 5 °C bis 14–15 %. Dadurch liegt die Mindestleistung bei −4 bis −1 °C bei 2,1–2,2 kW, bei 0 bis 4 °C bei 1,7–1,85 kW und ab 5 °C bei 1,45–1,7 kW. Zwischen −7 und −15 °C ist sie geschätzt (2,0 bis 1,7 kW, Verlauf bei 25 % Drehzahl fortgesetzt), weil Bild 9 bei −4 °C schon etwa 0,3 kW unter der Messung liegt; Messwerte bei starkem Frost fehlen noch. Bei 10/12 kW zeigt die Mindestleistungskurve bei +2 °C etwa 3,1 kW, die Tabelle nennt 2,1 kW als Modulationsbereich; der Rechner folgt der Kurve. Die Pumpenkennlinie PC0 stammt von der 7-kW-Anlage. Die Leistungskurven bei 45 und 55 °C Vorlauf (Bild 11 und 13) sind je Größe eingebaut, auch die Mindestleistung. Die Nenn-COP-Kurven der Unterlage (Bild 10, 12, 14) liegen bei 45 und 55 °C deutlich unter dem, was der Rechner liefert (bis etwa 30 %); sie gelten für den Nennpunkt mit Inneneinheit und sind mit den Tabellenwerten bei Maximalleistung nicht deckungsgleich. Bei Vorlauftemperaturen ab 45 °C ist der berechnete COP daher eher optimistisch. Je Größe ist der Abfall von 35 auf 55 °C an das SCOP-Verhältnis W55/W35 der Unterlage angeglichen. Wer Heizkörper oder ein schlecht gedämmtes Haus hat, kann den Regler „Zusätzlicher COP-Abfall über 35 °C“ (%/K, Standard 0, per `defaults: { copSlope: 1 }` voreinstellbar) erhöhen, etwa auf 1 bis 2 %/K, bis der Rechner zur gemessenen JAZ passt. Unterhalb von 35 °C Vorlauf hat der Regler keine Wirkung. Rückmeldungen mit Messwerten anderer Größen sind willkommen.
- Die JAZ-Karte nutzt `recorder/statistics_during_period`. Die Energiezähler der Wärmepumpe müssen also in der Langzeitstatistik stehen (Standard bei EMS-ESP-Entitäten mit `state_class`).

Ein eigener Helfer ist nicht nötig. Den Primärkreis-Durchfluss rechnet die Karte aus der Live-Modulation von PC0 (`sensor.boiler_heatingpumpmod`) mit der eingebauten Pumpenkennlinie. Für die Zeile „Gemessen (EMS-ESP)“ nutzt sie `sensor.boiler_hppower` und `sensor.boiler_hpcurrpower`, für die Temperaturbereiche der PC0-Modulation `sensor.boiler_hptl2`.

## Optionen

### Effizienz-Rechner

- `title`: Überschrift
- `defaults`: Startwerte der Regler (siehe oben)
- `entities`: abweichende Entitäten, auch im Karten-Editor einstellbar
- `controls`: Bereich und Schrittweite einzelner Regler, z. B. `loadKw: { min: 2, max: 20, step: 0.5 }`
- `shift`: Parallelverschiebung der Heizkurve (`room`, `offset`, `ref`), an der eigenen Anlage ermitteln
- `storage_key`: eigener Speicherplatz im Browser, wenn die Karte mehrfach verwendet wird

Reglerstellungen, Standardwerte und Bestwerte liegen nur im Browser (localStorage), nichts verlässt deinen Home Assistant.

### JAZ & SCOP

```yaml
type: custom:wp-jaz-card
scop35: 4.58          # SCOP laut Datenblatt bei 35 °C
scop55: 3.52          # SCOP laut Datenblatt bei 55 °C
season_start_month: 7 # Beginn der Heizperiode
```

Weitere Optionen: `heat_heating`, `heat_dhw`, `el_heating`, `el_dhw` (Listen möglich), `outdoor`, `months`, `min_kwh`.

## Regler „Zusätzlicher COP-Abfall über 35 °C“ einstellen

Der Regler senkt den berechneten COP für jedes Kelvin Vorlauftemperatur **über 35 °C** um den eingestellten Prozentsatz. Bei 2 %/K sind das −20 % bei 45 °C und −40 % bei 55 °C. Unter 35 °C Vorlauf wirkt er nicht, für eine Fußbodenheizung mit niedrigem Vorlauf bleibt er auf 0.

1. Zuerst die Anlage im Rechner richtig einstellen: Außeneinheit, Heizlast und Normaußentemperatur, Heizkurve (Fußpunkt, Auslegungstemperatur) und Heizgrenze.
2. Warten, bis die JAZ-Karte mehrere Heizmonate hat (besser eine ganze Heizperiode). Dort steht unter dem SCOP-Vergleich „Rechner-Modell … · gemessen −x %“.
3. Gehört die Abweichung zu einem hohen Vorlauf (Heizkörper, ungedämmtes Haus), den Wert so schätzen: **Abfall in %/K ≈ (1 − Messung ÷ Modell) ÷ (mittlerer Vorlauf − 35 K) × 100**. Beispiel: Modell 3,6, Messung 3,1 → 0,14; mittlerer Vorlauf 50 °C → 15 K → ca. 0,9 %/K.
4. Wert einstellen („Als Standard speichern“ oder `defaults: { copSlope: 0.9 }`), die JAZ-Karte neu laden und prüfen, ob die Abweichung gegen 0 geht. Bei Bedarf nachstellen. Sinnvolle Werte liegen meist zwischen 0 und 2 %/K, ein negativer Wert hebt den COP an, falls das Modell zu pessimistisch ist.

Nicht alle Abweichungen kommen von der Vorlauftemperatur. Heizstab-Betrieb (steckt in der Messung, nicht im Modell), Abtauphasen, Hilfsenergie und falsche Heizlast-Werte wirken ähnlich. Den Regler deshalb erst nach diesen Prüfungen und nur bei hohem Vorlauf verwenden.

## Hinweise

- Der Effizienz-Rechner ist ein Rechenmodell, kein Messgerät. Grundlage sind die Kennwerte der Buderus-Planungsunterlage WLW176i/186i AR (2024/04) und der Rechenkern des Simulators von **Matthias Röckl** ([bosch-buderus-wp.github.io](https://bosch-buderus-wp.github.io/), MIT-Lizenz, Verwendung vom Autor erlaubt). Details und Lizenztext in [NOTICE.md](NOTICE.md).
- Sind beide Karten installiert, zeigt die JAZ-Karte unter dem SCOP-Vergleich zusätzlich die „Rechner-Modell“-Arbeitszahl der Heizperiode (Außentemperatur je Monat, deine Reglerwerte aus dem Effizienz-Rechner, gewichtet mit der gemessenen Wärme) und die Abweichung der Messung davon. Hat der Rechner einen eigenen `storage_key`, gibt man ihn in der JAZ-Karte als `simulator_key` an.
- Die JAZ-Karte nutzt die internen Energiezähler der Wärmepumpe, keinen geeichten Zähler. Die reale JAZ liegt etwas niedriger, weil Hilfsenergie darin evtl. fehlt.
- Privates Hobbyprojekt, keine Verbindung zu Bosch oder Buderus. Die Namen sind Marken der jeweiligen Inhaber. Nutzung auf eigene Verantwortung; die Karten verändern keine Einstellungen an der Heizung.

Lizenz: [MIT](LICENSE), Drittcode siehe [NOTICE.md](NOTICE.md)
