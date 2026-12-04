# Poolsteuerung

Solare Poolheizung mit **ESPHome**, **Home Assistant** und einem **Shelly**.

Ein ESP32 misst die Temperatur auf dem Dach (Solarabsorber) und im Pool. Home Assistant vergleicht beide Werte und schaltet über den Shelly die Umwälzpumpe, sodass der Pool nur dann geheizt wird, wenn die Sonne genug Wärme liefert.

## Aufbau

```
ESP32 (ESPHome) ──WLAN──> Home Assistant ──> Shelly ──> Pumpe
  PT1000 (Dach)             Blueprint
  DS18B20 (Pool)
```

| Komponente | Aufgabe |
|---|---|
| Wemos D1 Mini32 (ESP32) | Messung und Übertragung der Temperaturen |
| PT1000 + MAX31865 (SPI) | Dachtemperatur |
| DS18B20 (1-Wire, 4,7 kΩ Pull-up) | Wassertemperatur |
| Shelly | Schaltet die Pumpe (`switch.shelly_pool_heizung`) |
| Home Assistant | Regelung per Blueprint |

## Verzeichnisse

- `esphome/pool-solar.yaml`: ESPHome-Konfiguration des Sensor-Knotens
- `esphome/secrets.yaml.example`: Vorlage für die Zugangsdaten
- `homeassistant/pool_temp_v7.yaml`: Blueprint mit der Regellogik
- `homeassistant/pool_solar_automation.yaml`: Beispiel-Automation, die das Blueprint verwendet

## Regelung

Die Pumpe wird alle 30 Sekunden neu bewertet:

1. **Automatik aus:** Pumpe aus.
2. **Sensorausfall:** Ist ein Fühler `unavailable` oder `unknown`, geht die Pumpe sofort aus.
3. **Überhitzungsschutz** (optional): Ist das Dach heißer als die Überhitzungstemperatur (Standard 60 °C) und der Pool unter der Maximaltemperatur, läuft die Pumpe, um den Absorber zu kühlen.
4. **Normalbetrieb:** Pumpe an, wenn *Dach − Pool* ≥ Einschalt-Differenz und der Pool unter Zieltemperatur und Maximaltemperatur liegt.
5. **Ausschalten:** Pumpe aus, wenn Ziel- oder Maximaltemperatur erreicht ist oder die Differenz unter die Ausschalt-Differenz fällt. Dabei gilt eine Mindestlaufzeit.

### Parameter des Blueprints

| Eingabe | Bedeutung |
|---|---|
| `solar_sensor`, `pool_sensor` | Temperaturfühler |
| `pump_switch` | Schalter der Pumpe |
| `auto_enable` | `input_boolean` für die Automatik |
| `overheat_enable` | `input_boolean` für den Überhitzungsschutz |
| `target_pool_temp` | `input_number` mit der Zieltemperatur |
| `max_pool_temp` | Maximaltemperatur des Pools (°C) |
| `delta_on` / `delta_off` | Ein- und Ausschalt-Differenz (K) |
| `overheat_temp` | Dachtemperatur für den Überhitzungsschutz (°C) |
| `min_runtime` | Mindestlaufzeit der Pumpe (Minuten) |

## Inbetriebnahme

1. `esphome/secrets.yaml.example` nach `secrets.yaml` kopieren und die Werte eintragen. Die Datei steht in der `.gitignore` und gehört nicht ins Repository.
2. `pool-solar.yaml` mit ESPHome auf den ESP32 flashen und in Home Assistant einbinden.
3. Die Helfer `input_boolean.pool_temperaturregelung`, `input_boolean.pool_temperatur_uberhitzung` und `input_number.pool_zieltemperatur` anlegen.
4. `pool_temp_v7.yaml` in Home Assistant unter `config/blueprints/automation/Pool/` ablegen.
5. Eine Automation aus dem Blueprint erstellen, zum Beispiel nach dem Muster von `pool_solar_automation.yaml`.

## Lizenz

Siehe [LICENSE](LICENSE).
