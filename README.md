# home_assistant

Blueprints Home Assistant partagés.

## Pilotage chauffage

[![Importer le blueprint dans Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftstelmaszyk%2Fhome_assistant%2Fblob%2Fmain%2Fblueprints%2Fchauffage_pilotage.yaml)

Fichier : [`blueprints/chauffage_pilotage.yaml`](blueprints/chauffage_pilotage.yaml)

Pilote le thermostat d'une pièce à partir d'un interrupteur général, d'un capteur de fenêtre, d'une présence et d'un planning. On crée une automatisation par pièce.

### Principe : l'état voulu est recalculé à chaque fois

L'automatisation ne réagit pas à chaque événement isolément. À chaque déclenchement, elle recalcule l'état voulu du thermostat à partir de toutes ses entrées, dans cet ordre de priorité :

| # | Situation | Thermostat |
|---|---|---|
| 1 | Interrupteur général coupé | éteint |
| 2 | Fenêtre ouverte | éteint |
| 3 | Personne à la maison | preset `away` |
| 4 | Consigne manuelle en cours | consigne conservée |
| 5 | Planning actif / inactif | preset `comfort` / `eco` |

Conséquences :
- un changement de planning ne rallume jamais une pièce dont la fenêtre est ouverte ;
- à la fermeture d'une fenêtre, la pièce reprend l'état voulu à cet instant, et non un état mémorisé à l'ouverture.

Elle se déclenche à chaque changement d'état d'une entrée et au démarrage de Home Assistant.

### Consigne manuelle

Régler une température à la main fait passer le thermostat en preset `none`. Le blueprint respecte cette consigne **jusqu'au prochain changement de planning** :
- elle survit à l'ouverture puis à la fermeture d'une fenêtre ;
- une absence l'annule : le thermostat passe en `away`, puis suit le planning au retour.

C'est le thermostat lui-même qui porte la consigne, aucun helper n'est nécessaire.

### Entrées

| Entrée | Type | Rôle |
|---|---|---|
| Thermostat | `climate` | Thermostat de la pièce, avec les presets `away`, `comfort` et `eco` |
| Interrupteur général | `input_boolean` | Autorise le chauffage (éteint en été, pendant de longues absences…) |
| Présence | `input_boolean` | Quelqu'un est-il à la maison ? |
| Planning | `schedule` | Périodes de confort |
| Fenêtre | `binary_sensor` (classe `opening`) | Capteur d'ouverture. Un capteur indisponible est traité comme une fenêtre fermée |

### Prérequis

Home Assistant 2024.10 ou plus récent, et un thermostat proposant les presets `away`, `comfort` et `eco`. Exemple avec `generic_thermostat` :

```yaml
climate:
  - platform: generic_thermostat
    name: Thermostat salon
    unique_id: thermostat_salon
    heater: switch.radiateur_salon
    target_sensor: sensor.temperature_salon
    away_temp: 16
    comfort_temp: 20.5
    eco_temp: 17.5
    precision: 0.1
    target_temp_step: 0.5
```

Conseil : ne pas définir `target_temp` ni `initial_hvac_mode`. Sans eux, le thermostat restaure au démarrage son mode, son preset et sa consigne d'avant. Avec eux, il repart sur des valeurs fixes, incohérentes avec le preset restauré.

### Limites connues

- Une consigne manuelle égale à la valeur d'un preset (par exemple 17,5 = `eco`) est vue comme ce preset, et non comme une consigne manuelle.
- Si le planning change pendant que Home Assistant est arrêté, une consigne manuelle est conservée au démarrage.

### Historique

- **2026-12-08** : recalcul de l'état voulu à chaque déclenchement, consigne manuelle, déclencheur au démarrage. **Changement incompatible** : l'entrée `entity_sauvegarde` est supprimée et `entity_precense` est renommée `entity_presence`. Mettre à jour les automatisations existantes, puis ré-importer le blueprint.
