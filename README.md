# Réseau de capteurs STM32

Projet d'acquisition, de transmission CAN et d'affichage IHM composé de
trois cartes Nucleo F103RB.

## Sommaire

- [Architecture](#architecture)
- [Protocole CAN](#protocole-can)
- [Firmware STM32](#firmware-stm32)
- [IHM Qt](#ihm-qt)
- [Test sans matériel](#test-sans-materiel)
- [Auteur](#auteur)
- [Dépannage](#depannage)

## Architecture

```text
Carte 1 : anémomètre + moteur Dynamixel
                    │
Carte 2 : VL6180X + pression + humidité ── CAN ── Adaptateur CAN ── PC/IHM
                    │
Carte 3 : MPU9250 + filtre Madgwick
```

Le dépôt contient :

```text
PROJET_FINAL/
├── WORKSPACE_RESCAPT_STM32CUBEIDE/
│   └── rescapt/                 Firmware STM32
├── WORKSPACE_QT/
│   ├── QT_RESCAPT/
│   │   ├── ihm_rescapt/         IHM Qt
│   │   └── tools/               Simulateur CAN
│   └── ...
└── README.md
```

## Protocole CAN

Toutes les valeurs multi-octets sont envoyées en **big-endian**.

### Carte 1 — Moteur et anémomètre

| ID | Direction | Période | Contenu |
|---:|:---|---:|---|
| `0x11` | Carte -> PC | 500 ms | Vent, impulsions, mode moteur, rotation, consigne |
| `0x12` | PC -> carte | 200 ms | Mode, vitesse manuelle et seuil automatique |

#### Trame `0x11`

| Octets | Champ | Format |
|---:|---|---|
| `0-1` | Vent | `uint16`, km/h × 100 |
| `2-3` | Nombre d'impulsions | `uint16` |
| `4` | Mode | `0 = arrêt`, `1 = manuel`, `2 = automatique` |
| `5` | État | `0 = arrêté`, `1 = en rotation` |
| `6-7` | Consigne Dynamixel | `int16` |

#### Trame `0x12`

| Octets | Champ | Format |
|---:|---|---|
| `0` | Mode moteur | `0`, `1` ou `2` |
| `1-2` | Vitesse manuelle | `int16`, unité Dynamixel |
| `3-4` | Seuil automatique | `uint16`, km/h × 100 |

### Carte 2 — VL6180X et environnement

| ID | Direction | Période | Contenu |
|---:|:---|---:|---|
| `0x21` | Carte -> PC | 200 ms | Mode, distance ou luminosité |
| `0x22` | Carte -> PC | 500 ms | Pression et température |
| `0x23` | Carte -> PC | 500 ms | Humidité et température |
| `0x24` | PC -> carte | 200 ms | Mode VL6180X |

#### Trame `0x21`

| Octets | Champ |
|---:|---|
| `0` | `0 = distance`, `1 = luminosité` |
| `1-4` | Valeur `uint32` en mm ou lux |

### Carte 3 — Centrale inertielle MPU9250

| ID | Direction | Période | Contenu |
|---:|:---|---:|---|
| `0x31` | Carte -> PC | 20 ms | Quaternion Madgwick |
| `0x32` | Carte -> PC | 100 ms | Accélération sur trois axes |
| `0x33` | Carte -> PC | 100 ms | Gyroscope sur trois axes |
| `0x34` | PC -> carte | À la demande | Remise à zéro |

- Quaternion : quatre valeurs `int16`, multipliées par 10 000.
- Accélération : trois valeurs `int16` en mg.
- Gyroscope : trois valeurs `int16` en 0,1 °/s.
- Commande de remise à zéro : octet `0x01`.

## Firmware STM32

### Sélection de la carte

Dans `WORKSPACE_RESCAPT_STM32CUBEIDE/rescapt/src/main.c`, définir
exactement une seule carte :

```c
#define VL6180X_PRESS_HUM_TEMP 1
#define MPU9250                0
#define DYN_ANEMO              0
```

Configurations disponibles :

| Carte | Configuration |
|---|---|
| VL6180X + IKS01A2 | `VL6180X_PRESS_HUM_TEMP = 1` |
| MPU9250 | `MPU9250 = 1` |
| Dynamixel + anémomètre | `DYN_ANEMO = 1` |

Une erreur de compilation est volontairement générée si aucune carte ou
plusieurs cartes sont sélectionnées.

### Compilation avec STM32CubeIDE

1. Importer le workspace `WORKSPACE_RESCAPT_STM32CUBEIDE`.
2. Cocher le projet `rescapt`.
3. Sélectionner la carte dans `main.c`.
4. Compiler avec **Project → Build**.
5. Flasher la carte avec **Run** ou **Debug**.
6. Répéter avec le choix correspondant pour les trois cartes.

### Compilation en ligne de commande

```bash
cd WORKSPACE_RESCAPT_STM32CUBEIDE/rescapt
make -f Makefile.cli BOARD=VL
make -f Makefile.cli BOARD=MPU
make -f Makefile.cli BOARD=ANEMO
```

Les fichiers générés sont placés dans `build/<CARTE>/`.

Pour flasher la dernière carte compilée :

```bash
make -f Makefile.cli BOARD=VL flash
```

Le flash nécessite `st-flash` ou `STM32_Programmer_CLI`.

### Configuration matérielle

| Élément | Configuration |
|---|---|
| Anémomètre | Signal sur `PA8 / TIM1` |
| Dynamixel | USART1, 57 600 bauds, ID `1`, protocole 2.0 |
| MPU9250 | Immobile pendant environ 2 secondes après reset |
| CAN | 500 kbit/s, terminaison de 120 Ω aux deux extrémités |

La vitesse de l'anémomètre peut être ajustée avec
`WIND_KMH_PER_HZ` dans `main.c`. Sa valeur initiale est de 2,4 km/h par Hz
et doit être vérifiée selon l'anémomètre utilisé.

## IHM Qt

![Capture d'écran de l'IHM Qt du réseau de capteurs](images/ihm-rescapt.png)

### Dépendances

Fedora :

```bash
sudo dnf install qt6-qtbase-devel mesa-libGL-devel gcc-c++ make can-utils
```

Ubuntu / Debian :

```bash
sudo apt install qt6-base-dev libgl1-mesa-dev build-essential can-utils
```

Avec Qt 5, utiliser `qtbase5-dev`. Le fichier `.pro` prend en charge Qt 5
et Qt 6.

### Compilation

Avec Qt Creator :

1. Ouvrir `WORKSPACE_QT/QT_RESCAPT/ihm_rescapt/ihm_rescapt.pro`.
2. Construire puis lancer l'application.

En ligne de commande :

```bash
cd WORKSPACE_QT/QT_RESCAPT/ihm_rescapt
qmake6
make -j
```

Avec Qt 5, remplacer `qmake6` par `qmake`.

### Interface CAN

Configurer l'adaptateur SocketCAN :

```bash
sudo ip link set can0 type can bitrate 500000
sudo ip link set can0 up
```

Lancer l'IHM :

```bash
./ihm_rescapt can0
```

Sans interface explicite, l'application utilise `can0` :

```bash
./ihm_rescapt
```

Pour vérifier les trames reçues :

```bash
candump can0
```

## Test sans matériel

Créer une interface CAN virtuelle :

```bash
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set vcan0 up
```

Démarrer le simulateur :

```bash
cd WORKSPACE_QT/QT_RESCAPT
python3 tools/simulate_boards.py vcan0
```

Dans un autre terminal :

```bash
cd WORKSPACE_QT/QT_RESCAPT/ihm_rescapt
./ihm_rescapt vcan0
```

Le simulateur fournit les données des trois cartes et accepte les commandes
du moteur, le changement du mode VL6180X et la remise à zéro de l'IMU.

## Auteur

Ayoub Nouayti

## Fonctions de l'IHM

- Affichage des données des trois cartes dans une fenêtre unique.
- LED verte pour une carte reçue depuis moins de 1,5 seconde.
- Compteurs des trames reçues et envoyées.
- Jauges pour le vent, la pression, l'humidité, la température et le VL6180X.
- Courbes d'évolution des mesures.
- Affichage du quaternion et conversion en roulis, tangage et lacet.
- Visualisation 3D du MPU9250.
- Contrôle du moteur avec arrêt, vitesse manuelle et mode automatique.
- Sélection de la distance ou de la luminosité.
- Calcul de l'altitude barométrique et du point de rosée.

## Dépannage

| Problème | Vérifications |
|---|---|
| `Impossible d'ouvrir can0` | Interface absente ou inactive |
| LED rouge sur une carte | Mauvais firmware, débit incorrect ou câblage |
| Aucun message reçu | Vérifier `CANH/CANL`, les 120 Ω et le débit à 500 kbit/s |
| Une seule carte sur le bus | Brancher un adaptateur PC actif pour l'acquittement CAN |
| Pression ou humidité absente | Vérifier que le shield IKS01A2 est bien inséré |
| Message `NOT FOUND` | Vérifier l'alimentation, l'I2C et les adresses |
| Dérive importante de l'IMU | Garder la carte immobile au démarrage |
| Le module 3D ne bouge pas | Vérifier les trames `0x31` et l'alimentation du MPU9250 |

### Vérifier une carte en série

```bash
screen /dev/ttyACM0 115200
```

Ou avec `minicom` :

```bash
minicom -D /dev/ttyACM0 -b 115200
```

Exemples attendus :

- Carte 2 : `id=180`, puis `LPS22HB OK, HTS221 OK`.
- Carte 3 : `MPU9250 WhoAmI = 0x71`.
- Carte 1 : vitesse du vent et impulsions toutes les 500 ms.
