# Analyse du TP 1 : Bus I2C - Interfaçage STM32 & Capteurs

## Contexte et Objectifs
Ce TP s'inscrit dans le module "Bus et réseaux industriels" (ENSEA). L'objectif principal est de maîtriser la communication **I2C (Inter-Integrated Circuit)** en interférant un microcontrôleur **STM32 (Nucleo-64)** avec des capteurs environnementaux, spécifiquement le **BMP280** (pression/température) et potentiellement un accéléromètre (MPU9250/ADXL345).

Le STM32 agira en tant que **Maître (Master)** sur le bus, et les capteurs en tant qu'**Esclaves (Slaves)**.

## Matériel et Configuration

### Matériel
*   **Carte de développement** : STM32 Nucleo-64.
*   **Capteur cible** : BMP280 (Bosch Sensortec).
*   **Capteurs extension** : MPU9250 ou ADXL345.

### Connexions Physiques (Pinout Nucleo-64)
*   **I2C** : Broches **PB8** (SCL) et **PB9** (SDA) (standard Arduino).
*   **UART (Debug)** : Broches **PA2** (TX) et **PA3** (RX) reliées à l'interface ST-LINK/USB (UART2).
*   **Extension future** : Prévoir UART pour Raspberry Pi (TP2) et CAN (TP4).

## Étapes de Réalisation

### 1. Configuration du STM32 (STM32CubeIDE)
*   Création du projet avec support de la librairie **HAL**.
*   Configuration des périphériques : **I2C1** (ou autre), **USART2** (pour le debug).

### 2. Mise en place du Debug (Redirection `printf`)
Pour faciliter le débogage, la sortie standard `printf` doit être redirigée vers l'UART connecté au PC via USB.
*   **Fichier cible** : `stm32f4xx_hal_msp.c` (ou `main.c` selon structure).
*   **Méthode** : Surcharger `_io_putchar` (GCC) ou `fputc`.
*   **Code clé** : Utiliser `HAL_UART_Transmit` pour envoyer les caractères.

### 3. Communication I2C avec HAL
L'API HAL fournit deux primitives majeures :
*   `HAL_I2C_Master_Transmit(...)` : Pour écrire vers un registre esclave (ex: configurer le capteur, choisir l'adresse de lecture).
*   `HAL_I2C_Master_Receive(...)` : Pour lire les données renvoyées par l'esclave.

**Point de vigilance** : L'adresse I2C passée aux fonctions HAL doit être décalée d'un bit vers la gauche (`Adresse << 1`), le bit de poids faible (LSB) étant géré par le matériel pour le bit R/W.

### 4. Implémentation du Driver BMP280
Le développement suit une approche séquentielle :

1.  **Identification (Sanity Check)** :
    *   Lire le registre **ID** du BMP280.
    *   Vérifier la valeur retournée (généralement `0x58` pour le BMP280) pour valider la liaison I2C.

2.  **Configuration** :
    *   Écrire dans les registres de contrôle pour définir :
        *   Mode : **Normal**.
        *   Oversampling Pression : **x16**.
        *   Oversampling Température : **x2**.

3.  **Récupération de l'étalonnage (Trimming)** :
    *   Lire les registres contenant les constantes de calibration (dig_T1...T3, dig_P1...P9). Ces valeurs sont uniques à chaque capteur.

4.  **Boucle de Mesure** :
    *   Lire périodiquement les registres de données brutes (Raw ADC).
    *   **Compensation** : Appliquer les formules mathématiques fournies par Bosch (datasheet) pour convertir les valeurs brutes en Température (°C) et Pression (Pa/hPa) utilisables.
    *   *Note* : Utiliser l'implémentation en **entiers 32 bits** pour l'efficacité sur microcontrôleur (éviter les flottants si possible/demandé).

5.  **Affichage** : Transmettre les résultats calculés via l'UART.

### 5. Extension (Interfaçage Accéléromètre)
Une fois le BMP280 fonctionnel, reproduire la structure du driver pour un MPU9250 ou ADXL345 (Lecture ID -> Config -> Lecture Data).

## Points Critiques & Astuces
*   **Adresses I2C** : Vérifier l'adresse esclave (souvent `0x76` ou `0x77` pour le BMP280 selon la pin SDO).
*   **Séquence de lecture** : Pour lire un registre, il faut souvent faire un "Write" (envoi de l'adresse du registre) sans "Stop", suivi d'un "Read".
*   **Endianness** : Le BMP280 envoie souvent MSB ou LSB first, bien vérifier l'assemblage des octets.

---

## 6. Implémentation Réalisée (Détails)

L'implémentation du driver BMP280 a été découpée de manière modulaire pour respecter les bonnes pratiques de développement embarqué.

### 6.1 Architecture des Fichiers
*   **`Core/Inc/bmp280.h`** : Contient les définitions des registres (ID, RESET, CALIB, DATA), l'adresse I2C (0x76 << 1), la structure de données de calibration (`BMP280_CalibData`), et les prototypes de fonctions.
*   **`Core/Src/bmp280.c`** : Contient l'implémentation logique (Configuration, Lecture, Compensation).
*   **`Core/Src/main.c`** : Intègre l'initialisation et la boucle de mesure principale.

### 6.2 Fonctions Clés

#### `BMP280_Init()`
Cette fonction orchestre le démarrage du capteur :
1.  **Vérification ID** : Lit le registre `0xD0`. Si la valeur n'est pas `0x58`, l'initialisation échoue (sécurité).
2.  **Lecture Calibration** : Charge les 24 octets de constantes d'étalonnage (`dig_T1` à `dig_P9`) depuis le registre `0x88`. Ces valeurs sont stockées dans une structure statique globale pour être utilisées lors des calculs.
3.  **Configuration** : Écrit dans `CTRL_MEAS` (0xF4) pour activer le mode **Normal**, avec un oversampling Pression x16 et Température x2.

#### `BMP280_ReadTemperaturePressure(float *temp, float *press)`
C'est le cœur du driver, exécuté périodiquement :
1.  **Burst Read** : Lit 6 octets d'un coup à partir de `0xF7` (Press_MSB, Press_LSB, Press_XLSB, Temp_MSB, Temp_LSB, Temp_XLSB) pour assurer la cohérence temporelle des données.
2.  **Reconstruction 20-bit** : Assemble les octets pour former les valeurs ADC brutes (`adc_P`, `adc_T`).
3.  **Compensation Mathématique** :
    *   Utilise l'algorithme **entier 32-bit/64-bit** recommandé par Bosch (Datasheet). Cela évite l'usage coûteux de flottants sur le microcontrôleur pour les calculs intermédiaires.
    *   La variable `t_fine` (température fine) est calculée en premier et sert de base pour la compensation de la pression.
4.  **Conversion Finale** : Les résultats finaux (centi-degrés et Pression Q24.8) sont convertis en `float` (°C et Pa) uniquement à la toute fin pour faciliter l'affichage et l'utilisation par l'application.

### 6.3 Intégration dans `main.c`
*   **Redirection `printf`** : La fonction `__io_putchar` a été surchargée pour utiliser `HAL_UART_Transmit` sur l'USART2, permettant l'affichage sur le terminal série du PC.
*   **Boucle Infinie** :
    *   Appelle `BMP280_ReadTemperaturePressure`.
    *   Affiche les valeurs formatées (`%.2f`) via `printf`.
    *   Attend 1 seconde (`HAL_Delay(1000)`) avant la prochaine mesure.

---

## 7. Extension : Driver MPU-9250 (Accéléromètre/Gyroscope)

Pour compléter l'analyse environnementale, un driver pour le capteur inertiel **MPU-9250** a été ajouté. Le MPU-9250 est un module "9-axis" (Accéléromètre + Gyroscope + Magnétomètre). Nous nous concentrons ici sur l'Accéléromètre et le Gyroscope.

### 7.1 Architecture Spécifique
*   **`Core/Inc/mpu9250.h`** : Définit l'adresse I2C (`0x68 << 1`), l'ID attendu (`0x71`), et la structure de données `MPU9250_Data` contenant 6 floats (Accel X,Y,Z et Gyro X,Y,Z).
*   **`Core/Src/mpu9250.c`** : Implémente l'initialisation et la lecture brute des registres.

### 7.2 Workflow du Driver MPU9250

#### 1. Initialisation (`MPU9250_Init`)
Contrairement au BMP280, le MPU-9250 démarre en **mode Sleep**. L'initialisation est donc critique :
1.  **Check ID** : Lecture du registre `WHO_AM_I` (0x75). On attend `0x71`.
2.  **Wake Up** : Écriture de `0x00` dans le registre `PWR_MGMT_1` (0x6B) pour sortir du mode veille et activer l'oscillateur interne.

#### 2. Lecture des Données (`MPU9250_ReadAccel` / `MPU9250_ReadGyro`)
La lecture se fait également par rafale (Burst Read) pour garantir la cohérence des axes X, Y, Z à un instant *t*.
*   **Registres Accéléromètre** : Débutent à `0x3B` (`ACCEL_XOUT_H`). On lit 6 octets.
*   **Registres Gyroscope** : Débutent à `0x43` (`GYRO_XOUT_H`). On lit 6 octets.
*   **Conversion** : Les valeurs brutes (int16) sont converties en unités physiques (g et °/s) via les facteurs de sensibilité par défaut :
    *   **Accéléromètre** (Plage +/- 2g) : Diviseur `16384.0`.
    *   **Gyroscope** (Plage +/- 250°/s) : Diviseur `131.0`.

### 7.3 Exemple de Sortie Terminal
Une fois les deux capteurs intégrés, le terminal affiche :
```text
---Test UART2---
BMP280 found (ID: 0x58). Configuring...
MPU9250 found (ID: 0x71). Waking up...
BMP280 -> Temp: 24.50 C, Press: 101325.00 Pa
MPU9250 -> Accel: [0.02, -0.05, 0.98] g
MPU9250 -> Gyro:  [0.10, -0.22, 0.05] dps
```
