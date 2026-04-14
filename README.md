# 📡 SAE3.01 – Internet des Objets (IoT) – LoRaWAN  
Projet de localisation de balises pour une course d’orientation

## 📝 Description du Projet
La SAE3.01 consiste à concevoir une infrastructure IoT complète permettant de localiser en temps réel des balises LoRaWAN dans une forêt.  
Chaque balise envoie périodiquement sa position GPS via le réseau LoRaWAN, une passerelle (gateway) reçoit ces données et les transmet à un serveur réseau (TTN ou ChirpStack).  
Une application Android affiche ensuite la position des balises sur une carte pour permettre aux joueurs de les retrouver.

L’objectif principal est de programmer une carte **Seeeduino T1000‑E LoRaWAN** pour transmettre automatiquement ses coordonnées toutes les 10 secondes, puis d’exploiter ces données dans une application mobile.

---

## 🏗️ Architecture du Système

| Élément | Rôle | Technologie |
|--------|------|-------------|
| **Balise LoRaWAN (Seeeduino T1000‑E)** | Récupère sa position GPS et l’envoie en uplink | LoRa / GNSS |
| **Gateway Dragino LPSN8** | Reçoit les paquets LoRa et les transfère au serveur | LoRaWAN 868 MHz |
| **Serveur Réseau (TTN / ChirpStack)** | Authentifie, décode et stocke les données | OTAA, AES‑128 |
| **Application Android** | Affiche la position des balises sur une carte | MQTT / JSON / OSMDroid |

---

## 🎯 Objectifs Techniques
- Programmer la carte Seeeduino via **Arduino IDE**  
- Activer la balise via **OTAA** (DevEUI, AppEUI, AppKey)  
- Encoder les coordonnées GPS en **8 octets** (4 pour la latitude, 4 pour la longitude)  
- Respecter les contraintes LoRaWAN (Duty Cycle, SF, BW)  
- Configurer TTN pour décoder les données (Payload Formatter)  
- Développer une application Android affichant la position en temps réel  

---

## 📡 Fonctionnement LoRaWAN (Résumé)
- Transmission longue portée (jusqu’à plusieurs km)  
- Très faible consommation (idéal pour objets sur batterie)  
- Topologie en étoile : **Node → Gateway → Network Server → Application**  
- Sécurité renforcée : chiffrement AES‑128 (NwkSKey / AppSKey)  
- Classe A : envoi uplink + deux fenêtres de réception  

---

## 📍 Résultat Attendu
À la fin du projet, l’infrastructure doit permettre :  
- d’envoyer automatiquement la position GPS toutes les 10 secondes,  
- de visualiser en temps réel la balise sur une carte Android,  
- d’assurer une communication fiable, sécurisée et conforme au protocole LoRaWAN.

---

## ✔️ Mots‑clés
`LoRaWAN` • `IoT` • `Seeeduino T1000‑E` • `GPS` • `TTN` • `ChirpStack` • `MQTT` • `Android` • `OSMDroid`

