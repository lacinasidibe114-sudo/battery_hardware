<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:070A10,55:0B2A33,100:0FB5A0&text=battery_hardware&fontColor=E8F3F1&fontSize=46&fontAlignY=36&desc=T%C3%A9l%C3%A9m%C3%A9trie%20batterie%20INA226%20%C2%B7%20ros2_control&descAlignY=57&descSize=17&animation=fadeIn" alt="battery_hardware : Télémétrie batterie INA226 · ros2_control" width="100%" />

<p>
  <img src="https://img.shields.io/badge/ROS%202-Humble-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2 Humble" />
  <img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++ 17" />
  <img src="https://img.shields.io/badge/ros2__control-hardware-0F766E?style=flat-square" alt="ros2_control hardware" />
  <img src="https://img.shields.io/badge/Arduino-firmware-00878F?style=flat-square&logo=arduino&logoColor=white" alt="Arduino firmware" />
  <img src="https://img.shields.io/badge/Licence-Apache%202.0-64748B?style=flat-square" alt="Licence Apache 2.0" />
</p>

<p><b><a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">Portfolio</a> · <a href="https://github.com/lacinasidibe114-sudo">Tous mes projets</a></b></p>

<sub>Boîte à outils <code>ros2_control</code> : <a href="https://github.com/lacinasidibe114-sudo/jga25_hardware">jga25_hardware</a> · <a href="https://github.com/lacinasidibe114-sudo/servo_moteur">servo_moteur</a> · <a href="https://github.com/lacinasidibe114-sudo/mpu6050_hardware">mpu6050_hardware</a> · <b>battery_hardware</b> · <a href="https://github.com/lacinasidibe114-sudo/pca_servo_hardware">pca_servo_hardware</a></sub>

</div>

> **Interface ROS 2 de télémétrie batterie basée sur `ros2_control`, Arduino et INA226**

`battery_hardware` est un package ROS 2 permettant de lire les mesures électriques d'une batterie via un capteur **INA226** connecté à un **Arduino**, puis de les intégrer dans l'écosystème ROS 2 avec une interface matérielle C++ `hardware_interface::SensorInterface`.

Le package :

- lit la tension, le courant et la puissance sur une liaison série USB ;
- expose ces valeurs comme interfaces d'état `ros2_control` ;
- publie un message standard `sensor_msgs/msg/BatteryState` sur `/battery_state` ;
- fournit un nœud de surveillance avec alertes de niveau ;
- inclut un firmware Arduino, une description URDF/Xacro et un launch file de test.

> **Attention :** ce projet est destiné à l'intégration et au prototypage robotique. Vérifiez le câblage, les limites électriques du capteur et les seuils de batterie avant toute utilisation sur un système réel.

## Sommaire

- [Vue d'ensemble](#vue-densemble)
- [Architecture](#architecture)
- [Structure du dépôt](#structure-du-dépôt)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Câblage et configuration matérielle](#câblage-et-configuration-matérielle)
- [Compilation](#compilation)
- [Utilisation](#utilisation)
- [Interfaces ROS 2](#interfaces-ros-2)
- [Protocole série](#protocole-série)
- [Configuration](#configuration)
- [Surveillance et alertes](#surveillance-et-alertes)
- [Dépannage](#dépannage)
- [Développement et validation](#développement-et-validation)
- [Limites connues](#limites-connues)
- [Sécurité électrique](#sécurité-électrique)
- [Licence](#licence)

## Vue d'ensemble

```text
 Batterie / alimentation
          │
          ▼
      INA226
   (I2C : tension,
    courant, puissance)
          │ I2C
          ▼
      Arduino
  (firmware 10 Hz)
          │ USB série
          │ 115200 bauds
          ▼
 ┌─────────────────────────────┐
 │ battery_hardware             │
 │ C++ SensorInterface          │
 │ - ouverture du port série    │
 │ - parsing des trames         │
 │ - état ros2_control          │
 │ - publication BatteryState   │
 └──────────────┬──────────────┘
                │
                ├── /battery_state
                │   sensor_msgs/msg/BatteryState
                │
                └── interfaces ros2_control
                    voltage / current / power
                              │
                              ▼
                  battery_monitor.py
                  seuils et alertes
```

### Flux de données

1. L'INA226 mesure la tension du bus, le courant et la puissance.
2. L'Arduino interroge le capteur toutes les 100 ms.
3. Le firmware envoie une ligne ASCII terminée par `\n`.
4. `BatteryInterface::read()` lit et parse la trame série.
5. Les valeurs sont mises à jour dans les interfaces d'état `ros2_control`.
6. Le plugin publie un `sensor_msgs/msg/BatteryState`.
7. `battery_monitor.py` calcule un niveau approximatif et journalise les alertes.

## Architecture

### Composants

| Composant | Technologie | Responsabilité |
| --- | --- | --- |
| `battery_interface.cpp` | C++ / `ros2_control` | Connexion série, parsing et publication ROS 2 |
| `battery_firmware.ino` | Arduino C++ | Lecture I2C du INA226 et émission des mesures |
| `battery_robot.urdf.xacro` | URDF/Xacro | Description minimale du système contrôlé |
| `battery_control.xacro` | `ros2_control` | Déclaration du plugin et des interfaces |
| `battery_test.launch.py` | ROS 2 Launch | Démarrage de `ros2_control_node` |
| `battery_monitor.py` | Python / `rclpy` | Surveillance, calcul de niveau et alertes |

### Cycle de vie du plugin

Le plugin implémente les étapes standard d'un `SensorInterface` :

| Méthode | Rôle |
| --- | --- |
| `on_init()` | Lit les paramètres URDF, initialise les valeurs et crée le publisher |
| `export_state_interfaces()` | Exporte `voltage`, `current` et `power` |
| `on_activate()` | Ouvre et configure le port série |
| `read()` | Lit une trame, met à jour les mesures et publie `BatteryState` |
| `on_deactivate()` | Ferme proprement le port série |

## Structure du dépôt

```text
battery_hardware/
├── README.md
├── LICENSE
├── CMakeLists.txt
├── package.xml
├── battery_hardware.xml              # Manifest pluginlib
├── include/
│   └── battery_hardware/
│       └── battery_interface.hpp     # API C++ du plugin
├── src/
│   └── battery_interface.cpp         # Implémentation ros2_control
├── arduino/
│   └── battery_firmware.ino          # Firmware INA226
├── config/
│   └── controllers.yaml              # Fréquence de mise à jour
├── launch/
│   └── battery_test.launch.py        # Lancement du contrôleur
├── scripts/
│   └── battery_monitor.py             # Moniteur de sécurité
└── urdf/
    ├── battery_control.xacro         # Bloc ros2_control
    └── battery_robot.urdf.xacro      # Robot minimal
```

## Prérequis

### Environnement logiciel

- Ubuntu compatible avec votre distribution ROS 2 ;
- ROS 2 avec `ament_cmake`, `ros2_control` et `controller_manager` ;
- `colcon` et `rosdep` ;
- compilateur C++ compatible C++14 ou supérieur ;
- Arduino IDE ou Arduino CLI ;
- bibliothèque Arduino `Adafruit INA226`.

### Dépendances ROS 2

Le package utilise notamment :

- `rclcpp` ;
- `rclcpp_lifecycle` ;
- `hardware_interface` ;
- `pluginlib` ;
- `sensor_msgs` ;
- `rclpy`.

### Dépendances système

Le build utilise `pkg-config` pour détecter **LibSerial**. Sur Ubuntu, installez au minimum :

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  pkg-config \
  libserial-dev \
  python3-colcon-common-extensions \
  python3-rosdep
```

Installez ensuite les dépendances ROS correspondant à votre distribution :

```bash
sudo apt install -y \
  ros-$ROS_DISTRO-ros2-control \
  ros-$ROS_DISTRO-ros2-controllers \
  ros-$ROS_DISTRO-controller-manager \
  ros-$ROS_DISTRO-sensor-msgs \
  ros-$ROS_DISTRO-pluginlib
```

Adaptez les noms de paquets si votre distribution ROS 2 utilise une nomenclature différente.

## Installation

### 1. Créer un workspace ROS 2

```bash
mkdir -p ~/battery_ws/src
cd ~/battery_ws/src
git clone https://github.com/lacinasidibe114-sudo/battery_hardware.git
cd ~/battery_ws
```

### 2. Initialiser les dépendances

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

### 3. Compiler

```bash
cd ~/battery_ws
colcon build --symlink-install --packages-select battery_hardware
source install/setup.bash
```

Pour vérifier que le plugin est installé :

```bash
ros2 pkg prefix battery_hardware
```

## Câblage et configuration matérielle

### Connexion logique

Le firmware utilise l'adresse I2C `0x40` et attend un INA226 connecté au bus I2C de l'Arduino.

```text
INA226                 Arduino
────────────────────────────────
VCC       ────────────  3.3 V ou 5 V selon le module
GND       ────────────  GND
SDA       ────────────  SDA
SCL       ────────────  SCL
```

Le courant doit traverser le shunt du INA226 selon le sens prévu par le module :

```text
Source +  ─── VIN+  INA226  VIN- ─── Charge +
Source -  ─────────────────────────── Charge -
```

Vérifiez impérativement la documentation de votre breakout INA226 avant de connecter une batterie.

### Paramètres électriques du firmware

Dans `arduino/battery_firmware.ino`, vérifiez au minimum :

```cpp
ina226.begin(0x40);
ina226.setResistance(0.1);
ina226.setMaxCurrent(3.2);
```

- `0x40` doit correspondre à l'adresse I2C réelle du module ;
- `setResistance()` doit correspondre à la valeur physique du shunt ;
- `setMaxCurrent()` doit rester compatible avec le capteur et le shunt ;
- une mauvaise valeur de shunt entraîne des mesures de courant et de puissance incorrectes.

### Téléverser le firmware

1. Ouvrir `arduino/battery_firmware.ino` dans Arduino IDE.
2. Installer la bibliothèque **Adafruit INA226**.
3. Sélectionner la carte et le port série.
4. Téléverser le firmware.
5. Ouvrir le moniteur série à **115200 bauds**.
6. Vérifier la présence de trames similaires à :

```text
V:12.45 I:1.250 P:15.56
```

Le message `INA226 prêt !` confirme que le capteur a été détecté.

## Compilation

Compilation complète :

```bash
cd ~/battery_ws
source /opt/ros/$ROS_DISTRO/setup.bash
colcon build --symlink-install
source install/setup.bash
```

Compilation ciblée :

```bash
colcon build --symlink-install --packages-select battery_hardware
```

En cas d'erreur de détection LibSerial :

```bash
pkg-config --modversion libserial
pkg-config --cflags --libs libserial
```

Si `pkg-config` ne trouve pas LibSerial, installez `libserial-dev`, puis relancez le build depuis un terminal où ROS 2 est sourcé.

## Utilisation

### 1. Vérifier le port série

Branchez l'Arduino puis identifiez son port :

```bash
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
```

Pour observer directement les trames :

```bash
stty -F /dev/ttyUSB0 115200 cs8 -cstopb -parenb
cat /dev/ttyUSB0
```

Remplacez `/dev/ttyUSB0` par le port réel.

Pour éviter d'exécuter ROS 2 en root, ajoutez votre utilisateur au groupe série :

```bash
sudo usermod -aG dialout "$USER"
```

Déconnectez-vous puis reconnectez-vous pour appliquer ce changement.

### 2. Configurer le port dans Xacro

Le port est défini dans `urdf/battery_control.xacro` :

```xml
<param name="device">/dev/ttyUSB0</param>
```

Adaptez-le si l'Arduino apparaît sous `/dev/ttyACM0` ou sous un chemin persistant `/dev/serial/by-id/...`.

L'utilisation d'un chemin `/dev/serial/by-id/` est recommandée lorsque plusieurs périphériques USB sont présents.

### 3. Démarrer l'interface

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source ~/battery_ws/install/setup.bash
ros2 launch battery_hardware battery_test.launch.py
```

Le launch file :

1. charge `battery_robot.urdf.xacro` ;
2. démarre `controller_manager/ros2_control_node` ;
3. configure la fréquence de lecture définie dans `config/controllers.yaml`.

### 4. Lire les mesures

Dans un second terminal :

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
source ~/battery_ws/install/setup.bash
ros2 topic echo /battery_state
```

Vérifier la fréquence :

```bash
ros2 topic hz /battery_state
```

### 5. Démarrer le moniteur

```bash
ros2 run battery_hardware battery_monitor.py
```

Le moniteur s'abonne à `/battery_state` et affiche les niveaux `OK`, `WARN` ou `ERROR`.

## Interfaces ROS 2

### Topic `/battery_state`

| Élément | Valeur |
| --- | --- |
| Nom | `/battery_state` |
| Type | `sensor_msgs/msg/BatteryState` |
| Publication | par le plugin C++ |
| Fréquence attendue | environ 10 Hz |

Champs actuellement renseignés :

| Champ | Source | Unité |
| --- | --- | --- |
| `header.stamp` | horloge du nœud ROS 2 | temps ROS |
| `voltage` | INA226 | volts |
| `current` | INA226 | ampères |
| `present` | valeur fixe dans l'implémentation actuelle | booléen |

Les autres champs du message `BatteryState` restent à leur valeur par défaut. Consultez la section [Limites connues](#limites-connues) avant d'utiliser `charge` comme une capacité réelle.

Exemple de commande :

```bash
ros2 topic echo --once /battery_state
```

### Interfaces `ros2_control`

Le capteur `battery_sensor` exporte trois interfaces d'état :

```text
battery_sensor/voltage
battery_sensor/current
battery_sensor/power
```

Ces interfaces sont déclarées dans `urdf/battery_control.xacro` :

```xml
<sensor name="battery_sensor">
  <state_interface name="voltage"/>
  <state_interface name="current"/>
  <state_interface name="power"/>
</sensor>
```

### Nœuds attendus

Après le lancement :

```bash
ros2 node list
ros2 control list_hardware_components
ros2 control list_hardware_interfaces
```

Les commandes `ros2 control` dépendent des outils installés dans votre distribution ROS 2.

## Protocole série

### Format

Le firmware envoie une ligne au format :

```text
V:<voltage> I:<current> P:<power>\n
```

Exemple :

```text
V:12.45 I:1.250 P:15.56
```

Le parser C++ attend exactement les trois préfixes `V:`, `I:` et `P:` :

```text
V:%f I:%f P:%f
```

Une ligne mal formée est ignorée et les dernières valeurs valides restent conservées en mémoire.

### Paramètres de communication

| Paramètre | Valeur |
| --- | --- |
| Débit | `115200 bauds` |
| Bits de données | `8` |
| Parité | aucune |
| Bits d'arrêt | `1` |
| Contrôle de flux | aucun |
| Fin de ligne | `\n` |
| Période firmware | `100 ms` |

## Configuration

### Fréquence de lecture

`config/controllers.yaml` définit :

```yaml
controller_manager:
  ros__parameters:
    update_rate: 10
```

La fréquence du contrôleur doit rester cohérente avec la fréquence d'émission de l'Arduino. Augmenter `update_rate` sans augmenter la fréquence firmware ne crée pas de nouvelles mesures.

### Port série

Le port est actuellement défini statiquement dans `urdf/battery_control.xacro` :

```xml
<param name="device">/dev/ttyUSB0</param>
```

Pour un déploiement reproductible, privilégiez :

```xml
<param name="device">/dev/serial/by-id/usb-...</param>
```

### Seuils du moniteur

`battery_monitor.py` utilise actuellement les valeurs suivantes :

```python
self.max_voltage = 12.6
self.min_voltage = 9.9
```

Ces seuils correspondent approximativement à une batterie LiPo 3S :

- 12,6 V : tension pleine ;
- 9,9 V : seuil bas, soit environ 3,3 V par cellule.

Adaptez impérativement ces valeurs à la chimie, au nombre de cellules et aux recommandations du fabricant.

## Surveillance et alertes

Le moniteur estime le niveau par interpolation linéaire :

```text
percentage = clamp(
  (voltage - min_voltage) / (max_voltage - min_voltage),
  0.0,
  1.0
)
```

Seuils actuels :

| Niveau estimé | Journal |
| --- | --- |
| `>= 30 %` | batterie OK |
| `15 % à 30 %` | avertissement |
| `< 15 %` | critique |

Cette estimation est une approximation basée uniquement sur la tension. Elle ne remplace pas un système de gestion batterie (BMS) ni une estimation de charge basée sur la capacité réelle.

## Dépannage

### Le plugin ne démarre pas

Vérifiez que le plugin est installé et exporté :

```bash
ros2 pkg prefix battery_hardware
grep -R "BatteryInterface" install/battery_hardware/share/battery_hardware
```

Recompilez après toute modification du plugin XML ou du code C++ :

```bash
colcon build --symlink-install --packages-select battery_hardware
source install/setup.bash
```

### `Impossible d'ouvrir /dev/ttyUSB0`

Vérifiez :

```bash
ls -l /dev/ttyUSB0
groups
```

Causes fréquentes :

- mauvais nom de périphérique ;
- câble USB uniquement destiné à la charge ;
- port occupé par Arduino Serial Monitor ;
- droits insuffisants ;
- utilisateur non membre du groupe `dialout`.

### Aucune donnée sur `/battery_state`

Diagnostiquez dans cet ordre :

```bash
ros2 node list
ros2 topic list
ros2 topic echo /battery_state
```

Puis vérifiez que l'Arduino émet réellement :

```bash
cat /dev/ttyUSB0
```

Si les trames sont absentes, inspectez l'alimentation, le câblage I2C, l'adresse du INA226 et les logs Arduino.

### Le message `INA226 non connecté`

Vérifiez :

- SDA et SCL ;
- masse commune ;
- alimentation du module ;
- adresse I2C ;
- compatibilité des niveaux logiques ;
- présence des résistances de pull-up nécessaires.

### Les valeurs sont incorrectes

Les causes les plus probables sont :

- résistance de shunt mal renseignée dans `setResistance()` ;
- courant dépassant la plage configurée ;
- câblage du shunt dans le mauvais sens ;
- calibration du module INA226 incorrecte ;
- confusion entre tension de bus et tension d'une cellule.

### Le niveau de batterie est faux

Le pourcentage est calculé par tension linéaire et n'est pas une mesure de capacité. Adaptez `min_voltage` et `max_voltage` à votre batterie ou remplacez l'algorithme par une estimation adaptée à votre usage.

## Développement et validation

### Vérifications de base

```bash
colcon build --symlink-install --packages-select battery_hardware
colcon test --packages-select battery_hardware --event-handlers console_direct+
colcon test-result --verbose
```

### Vérification du package

```bash
ros2 pkg executables battery_hardware
ros2 interface show sensor_msgs/msg/BatteryState
```

### Test sans batterie réelle

Avant de connecter une batterie, utilisez si possible :

- une alimentation de laboratoire limitée en courant ;
- un INA226 correctement calibré ;
- une charge contrôlée ;
- un test du protocole série avec des trames simulées.

Ne court-circuitez jamais les bornes d'une batterie pour tester le capteur.

## Limites connues

- Le port série est configuré en dur dans le Xacro.
- Le plugin utilise un `rclcpp::Node` interne pour publier `/battery_state`.
- Le champ `present` est toujours publié à `true` lorsque la lecture est valide.
- Le champ `charge` du message `BatteryState` reçoit actuellement la puissance mesurée, ce qui n'est pas sémantiquement correct pour une capacité en ampère-heure.
- Aucun diagnostic ROS 2 dédié n'est encore publié pour distinguer une trame invalide, un timeout série ou une déconnexion.
- Les exceptions de lecture série sont absorbées par le code actuel ; les logs de diagnostic peuvent donc être limités.
- Le pourcentage du moniteur est une interpolation de tension et non une estimation de SoC fiable.
- Le firmware dépend de la bibliothèque Adafruit INA226 et de la configuration exacte du module utilisé.

### Améliorations recommandées

Pour un usage production, il est recommandé de :

1. rendre le port, le débit et les paramètres électriques configurables ;
2. publier `current`, `voltage`, `power` et `percentage` avec une sémantique `BatteryState` correcte ;
3. ajouter des diagnostics de connexion et de fraîcheur des mesures ;
4. publier `NaN` ou un état explicite lorsqu'une mesure devient obsolète ;
5. utiliser une règle udev ou `/dev/serial/by-id/` pour identifier l'Arduino ;
6. ajouter des tests unitaires du parser série ;
7. protéger le système contre les valeurs hors plage ;
8. documenter et tester les profils de batterie supportés.

## Sécurité électrique

- Respectez la tension maximale admissible par l'INA226, l'Arduino et le breakout utilisé.
- Vérifiez le courant maximal du shunt et du module avant de connecter la charge.
- Utilisez un fusible et une protection adaptée à la batterie.
- Ne travaillez pas sur une batterie gonflée, endommagée ou instable.
- N'alimentez pas un Arduino avec une tension dépassant ses spécifications.
- Vérifiez la polarité avant toute mise sous tension.
- Ne considérez pas `/battery_state` comme une protection matérielle : le logiciel ne remplace pas un BMS.

## Licence

Le fichier `LICENSE` à la racine du dépôt constitue la référence légale du projet. Vérifiez également les conditions de licence des bibliothèques Arduino, ROS 2 et LibSerial utilisées dans votre distribution.

## Auteur et dépôt

- **Mainteneur :** Lacina Sidibe
- **Dépôt :** [lacinasidibe114-sudo/battery_hardware](https://github.com/lacinasidibe114-sudo/battery_hardware)

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=110&color=0:0FB5A0,45:0B2A33,100:070A10" width="100%" alt="" />

<sub><b>Lacina Sidibé</b> · Élève-ingénieur Robotique &amp; IA · <a href="https://lacinasidibe114-sudo.github.io/lacina-portfolio/">Portfolio</a> · en recherche de PFE 2027</sub>

</div>
