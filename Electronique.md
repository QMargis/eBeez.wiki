# Réalisation électronique

## Eléments du kit électronique
 - Module ESP32, de préférence Firebeetle pour sa faible consommation
 - Capteur de poids sur base HX711
 - Capteur de température DS18B20
 - Capteur de température / humidité / pression atmosphérique BME280
 - INA226 pour acquérir de la donnée pendant la phase de développement

Organisation des besoins et des fichiers :

## main.cpp :
- setup (initialisation)
  * Configurations internes au microcontrôleur
- loop (boucle)
  * Acquisition de l'ensemble des données capteurs
  * Connection wifi
- connection wifi / retry

## peripheriques.cpp : configuration microcontrôleur
- watchdog (quel temps d'execution pour une boucle?)
- veille
 
## capteurs.cpp : drivers différents capteurs
- Initialisation capteur
- Lecture capteur
- Mise en veille capteur

## data.cpp : mise en forme des données et transmission
- 

## wifi.h :
- Donnees de connexion wifi --> N'est pas mis à jour sur Github



