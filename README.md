# home_assistant

Blueprints Home Assistant partagés.

## Pilotage chauffage

[![Importer le blueprint dans Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Ftstelmaszyk%2Fhome_assistant%2Fblob%2Fmain%2Fblueprints%2Fchauffage_pilotage.yaml)

Fichier : [`blueprints/chauffage_pilotage.yaml`](blueprints/chauffage_pilotage.yaml)

Pilote le thermostat d'une pièce à partir d'un interrupteur général, d'un capteur de fenêtre, d'une présence, d'un planning et, en option, d'un interrupteur de confort forcé. On crée une automatisation par pièce.

### Principe : l'état voulu est recalculé à chaque fois

L'automatisation ne réagit pas à chaque événement isolément. À chaque déclenchement, elle recalcule l'état voulu du thermostat à partir de toutes ses entrées, dans cet ordre de priorité :

| # | Situation | Thermostat |
|---|---|---|
| 1 | Interrupteur général coupé | éteint |
| 2 | Fenêtre ouverte | éteint |
| 3 | Personne à la maison | preset `away` |
| 4 | Consigne manuelle en cours | consigne conservée |
| 5 | Confort forcé allumé ou planning actif / sinon | preset `comfort` / `eco` |

Conséquences :
- un changement de planning ne rallume jamais une pièce dont la fenêtre est ouverte ;
- à la fermeture d'une fenêtre, la pièce reprend l'état voulu à cet instant, et non un état mémorisé à l'ouverture.

Elle se déclenche à chaque changement d'état d'une entrée et au démarrage de Home Assistant.

### Consigne manuelle

Régler une température à la main fait passer le thermostat en preset `none`. Le blueprint respecte cette consigne **jusqu'au prochain changement de planning ou de confort forcé** :
- elle survit à l'ouverture puis à la fermeture d'une fenêtre ;
- une absence l'annule : le thermostat passe en `away`, puis suit le planning au retour.

C'est le thermostat lui-même qui porte la consigne, aucun helper n'est nécessaire.

### Confort forcé (facultatif)

Un interrupteur (`input_boolean`) qui, allumé, fait comme si le planning était actif : toutes les pièces qui l'utilisent passent en `comfort` (par exemple un jour de télétravail). L'allumer ou l'éteindre met fin à une consigne manuelle, comme un changement de planning. Les priorités 1 à 3 s'appliquent toujours. Laissé vide, le blueprint se comporte comme avant.

Seuls les passages éteint ↔ allumé déclenchent l'automatisation : un passage par `unavailable` (rechargement des `input_boolean`) n'annule pas une consigne manuelle.

Le blueprint ne gère pas de durée. Pour que le confort forcé s'arrête tout seul, une minuterie et une automatisation suffisent :

```yaml
input_boolean:
  confort_force:
    name: Confort forcé
input_number:
  duree_confort_force:
    name: Durée du confort forcé
    min: 0.5
    max: 12
    step: 0.5
    unit_of_measurement: h
timer:
  confort_force:
    name: Minuterie confort forcé
    restore: true   # la minuterie reprend après un redémarrage
```

L'automatisation associée :
- bouton passé de `off` à `on` → `timer.start` avec `duration: "{{ (states('input_number.duree_confort_force') | float(0) * 3600) | int }}"` ;
- bouton passé de `on` à `off` → `timer.cancel` ;
- minuterie revenue à `idle` et bouton allumé → éteindre le bouton ;
- au démarrage de Home Assistant : bouton allumé sans minuterie active → éteindre le bouton.

### Entrées

| Entrée | Type | Rôle |
|---|---|---|
| Thermostat | `climate` | Thermostat de la pièce, avec les presets `away`, `comfort` et `eco` |
| Interrupteur général | `input_boolean` | Autorise le chauffage (éteint en été, pendant de longues absences…) |
| Présence | `input_boolean` | Quelqu'un est-il à la maison ? |
| Planning | `schedule` | Périodes de confort |
| Fenêtre | `binary_sensor` (classe `opening`) | Capteur d'ouverture. Un capteur indisponible est traité comme une fenêtre fermée |
| Confort forcé (facultatif) | `input_boolean` | Allumé, preset `comfort` comme si le planning était actif |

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
- Allumer le confort forcé pendant que l'interrupteur général est coupé n'annule pas une consigne manuelle : à la remise en marche, la pièce garde sa consigne.

### Historique

- **2026-12-12** : entrée facultative « Confort forcé » (`entity_forcage`). Changement compatible : les automatisations existantes fonctionnent sans modification.
- **2026-12-08** : recalcul de l'état voulu à chaque déclenchement, consigne manuelle, déclencheur au démarrage. **Changement incompatible** : l'entrée `entity_sauvegarde` est supprimée et `entity_precense` est renommée `entity_presence`. Mettre à jour les automatisations existantes, puis ré-importer le blueprint.
