mini-soc-lab
Un mini-SOC construit de zéro dans un laboratoire virtualisé : un SIEM (Wazuh), des machines surveillées, des attaques simulées dans un cadre contrôlé, et l'analyse de ce que la détection voit ou ne voit pas.
> **Avertissement.** Toutes les manipulations de ce dépôt sont réalisées dans un laboratoire isolé, sur mes propres machines virtuelles, à des fins d'apprentissage. Rien ici ne doit être reproduit sur un système qui ne vous appartient pas.
Objectif
Apprendre le travail d'analyste SOC par la pratique : déployer un SIEM, collecter les journaux d'une machine, simuler des attaques, repérer les trous de détection et écrire mes propres règles. Chaque étape est documentée, y compris les erreurs et leur correction.
Architecture actuelle
```
        PC Windows (hôte, VirtualBox)  192.168.56.1
                       |
         Réseau privé hôte 192.168.56.0/24
              |                        |
     wazuh-server               cible1 (agent Wazuh)
     192.168.56.10              192.168.56.20
     SIEM Wazuh 5.0.0           Ubuntu Server 26.04
     Ubuntu Server 26.04
```
À venir : OPNsense (pare-feu) avec Suricata (IDS/IPS), Parrot OS (machine attaquante) et une segmentation du réseau en zones.
Outils
Outil	Rôle	État
VirtualBox	Virtualisation	en place
Wazuh 5.0.0	SIEM / détection	en place
Ubuntu Server 26.04	Machines serveur et cible	en place
Parrot OS	Machine attaquante	à venir
OPNsense + Suricata	Pare-feu et IDS/IPS	à venir
Avancement
Phase 1 : mise en place du lab ✅
[x] VirtualBox et machines virtuelles
[x] Wazuh installé (tout-en-un)
[x] Première machine surveillée avec agent actif
[x] Snapshots de sauvegarde
Phase 2 : premiers tests de détection (en cours)
[x] Échecs de connexion SSH : collectés, non détectés
[x] Création et suppression d'un compte sur la cible
[ ] Comprendre le trou de détection et écrire une première règle personnalisée
[ ] Explorer les modules MITRE ATT&CK et PCI DSS
Phase 3 : attaques depuis Parrot OS
[ ] Scan réseau (Nmap)
[ ] Brute force SSH avec un outil dédié
[ ] Attaque web simple
[ ] Surveillance de l'intégrité des fichiers
Phase 4 : réseau
[ ] OPNsense et Suricata
[ ] Segmentation en zones
Phase 5 : rapport final
[ ] Rapport de synthèse et bilan
Writeups
N°	Titre	Statut
00	Journal d'installation du lab	terminé
01	Échecs SSH : collectés mais pas détectés	en cours
02	Création de compte sur la cible	en cours
Structure du dépôt
```
mini-soc-lab/
├── README.md
├── writeups/      # un document par scénario
└── captures/      # captures d'écran (sans aucune information sensible)
```
Ce dépôt ne contient aucun secret
Pas de mot de passe, de clé ni de jeton. Les adresses IP du lab sont des adresses privées.
Auteur
Sylvestre Domingo, étudiant ingénieur en cybersécurité et réseaux (ISEN, Junia Maroc).
Suivi du projet sur LinkedIn : https://www.linkedin.com/in/sylvestre-domingo-8873b9211/
