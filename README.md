# 🚌 Réseau multi-capteurs sur bus CAN

> Projet embarqué de collecte de mesures par des nœuds STM32 et de supervision depuis une interface Qt.

**STM32 · CAN 500 kbit/s · Qt / SocketCAN**

## ✨ Présentation

L'architecture est organisée autour de trois nœuds, chacun dédié à une fonction :

| Nœud | Fonction | Capteurs et actionneurs |
|:---:|---|---|
| `0x01` | Mesures environnementales | VL6180X (proximité et luminosité), LPS22HB (pression), HTS221 (température et humidité) |
| `0x02` | Orientation | MPU9250 (accéléromètre, gyroscope et magnétomètre), calcul des angles d'Euler |
| `0x03` | Mesure du vent et commande | Anémomètre et servomoteur Dynamixel |

L'interface Qt reçoit les trames CAN, affiche les mesures, permet de choisir le mode luminosité/distance et d'envoyer une consigne de vitesse.

## IHM

Voici une capture de l'interface Qt affichant les mesures environnementales, le vent, la commande moteur et l'orientation de l'IMU.

![Capture d'écran de l'IHM Qt](Projet-Reseau-de-Capteurs-main/images/ihm-rescapt.png)

La documentation détaillée du workspace et de son protocole CAN est disponible dans le [README du projet STM32/Qt](Projet-Reseau-de-Capteurs-main/README.md).

## 🔌 Identifiants CAN

### Commandes

| Identifiant | Destination |
|:---:|---|
| `0x01` | Nœud environnemental |
| `0x02` | Nœud inertiel |
| `0x03` | Nœud moteur/anémomètre |

### Mesures

| Identifiant | Donnée |
|:---:|---|
| `0x22` | Luminosité (VL6180X) |
| `0x23` | Distance (VL6180X) |
| `0x24` | Pression (LPS22HB) |
| `0x25` | Température (HTS221) |
| `0x26` | Humidité (HTS221) |
| `0x85` | Vitesse du vent |
| `0x95` | Angles d'orientation du MPU9250 |

Le firmware est configuré pour un débit de **500 kbit/s** (`CAN_BAUDRATE`).

## 🗂️ Contenu du dépôt

- [`rescapt/`](./rescapt/) — projet firmware STM32CubeIDE et pilotes associés.
- [`IHM_BUS_CAN/`](./IHM_BUS_CAN/) — interface de supervision Qt et accès SocketCAN.
- [`anemometer_node.c`](./anemometer_node.c) et [`mpu9250_node.c`](./mpu9250_node.c) — variantes firmware, chacune avec son propre `main`. Elles doivent être utilisées séparément de tout autre fichier contenant un point d'entrée `main`.
- [`Projet-Reseau-de-Capteurs-main/`](./Projet-Reseau-de-Capteurs-main/) — workspace STM32/Qt complémentaire, documentation détaillée et simulateur.

## 🧰 Environnement requis

- Carte STM32 NUCLEO-F103RB pour le projet situé dans `rescapt/`.
- Qt et Qt Creator pour l'interface graphique.
- Linux avec SocketCAN ; l'interface CAN utilisée par défaut est `can0`.
- Contrôleur CAN et capteurs/actionneurs adaptés au nœud testé.

## 🚀 Démarrage

1. Importer `rescapt/` dans STM32CubeIDE et sélectionner la configuration firmware à utiliser.
2. Ouvrir [`IHM_BUS_CAN/CAN_IHM.pro`](./IHM_BUS_CAN/CAN_IHM.pro) dans Qt Creator, puis compiler l'application.
3. Configurer l'interface CAN Linux à **500 kbit/s**, l'activer sous le nom `can0`, puis démarrer l'interface Qt.
4. Avant la mise sous tension, vérifier le câblage, l'alimentation et la terminaison du bus.

> Les variantes `anemometer_node.c` et `mpu9250_node.c` ne sont pas des exécutables prêts à lancer depuis l'interface Qt. Chacune doit être intégrée séparément à une cible firmware.

## 👤 Projet

Réalisé par **Ayoub Nouayti**.

## 📄 Crédits et licences

Le code original du projet est sous licence [MIT](./LICENSE). Les composants tiers conservent leurs propres licences et mentions de copyright ; consulter leurs fichiers source avant toute réutilisation.
