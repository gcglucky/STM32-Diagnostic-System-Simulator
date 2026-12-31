# Télémétrie sur STM32 · du capteur au journal SD

Ce prototype de véhicule associe des mesures de proximité et d’environnement à une horloge temps réel. La [maquette](maquette.jpeg) et le [câblage](circuit.jpeg) documentent le montage physique. Le [programme publié](telemetry_datalogger.ino) en reconstitue une partie.

![Carte et capteurs intégrés à la maquette](maquette.jpeg)

## Architecture du prototype

```mermaid
flowchart LR
  GPS[GPS] -->|UART| MCU[STM32]
  RTC[DS3231] -->|I2C| MCU
  HC[HC-SR04] -. Distance .-> MCU
  DHT[DHT11 et LDR] -. Environnement .-> MCU
  MCU -->|SPI| SD[Carte microSD]
  MCU -. Alertes .-> B[LED et buzzer]
```

Les flèches décrivent le montage. Les pointillés repèrent les lectures et alertes encore à implémenter dans la boucle. Le port GPS est initialisé à 9 600 bauds, mais le code ne décode pas encore les positions.

![Câblage du prototype sur plaque d’essai](circuit.jpeg)

## Cinq observations du prototype

Valeurs transcrites de la capture du 11 avril 2025. Il s’agit d’un relevé archivé, sans nouvel essai physique.

| Heure | Distance (cm) | Écart depuis le relevé précédent |
| --- | ---: | ---: |
| 09:00:01 | 43,91 | — |
| 09:00:03 | 39,82 | 2 s |
| 09:00:05 | 31,13 | 2 s |
| 09:00:08 | 21,40 | 3 s |
| 09:00:10 | 22,79 | 2 s |

Sur neuf secondes, la distance baisse de 22,51 cm jusqu’au quatrième relevé, puis remonte de 1,39 cm. La moyenne est de **31,81 cm**. Ces points ne permettent pas de déterminer la précision du capteur sans distance de référence.

![Console série montrant les cinq mesures et les confirmations d’écriture](logs.jpeg)

## Démonstration sans carte

Comparer chaque ligne de la capture au tableau, puis recalculer les indicateurs avec Python 3.

```python
from statistics import mean
cm = [43.91, 39.82, 31.13, 21.40, 22.79]
print(round(mean(cm), 2), min(cm), max(cm))
# 31.81 21.4 43.91
```

## État du programme

À la révision 75565cf, le sketch Arduino C++ utilise Wire, SPI, SD, RTClib, DHT et TinyGPS++. La fonction `logEvenement` ouvre `datalog.txt` et écrit l’heure au format [HH:MM:SS], le type et le message. La date visible sur la console ne figure pas dans cette fonction.

La boucle `loop()` attend deux secondes sans appeler le journal ni lire les capteurs. Pour reproduire la capture sur carte, il reste à intégrer ces lectures, à définir les seuils et à comparer le fichier SD à la console.
