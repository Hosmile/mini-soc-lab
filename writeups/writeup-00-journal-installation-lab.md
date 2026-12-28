# Writeup 00 : journal d'installation du lab (mini-SOC)

**Statut : phase 1 terminée** (SIEM installé, première machine surveillée connectée). OPNsense, Suricata et Parrot OS viennent ensuite.

## 1. Objectif

Monter, sur un seul ordinateur portable, un laboratoire virtualisé qui me permet de simuler des attaques contrôlées et d'analyser ce qu'un SIEM en détecte. Ce document raconte la mise en place, **y compris les problèmes rencontrés et leur correction**.

## 2. Architecture actuelle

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

- Chaque VM a une seconde carte en **NAT** pour accéder à Internet (installations, mises à jour).
- À venir : OPNsense (pare-feu) avec Suricata (IDS/IPS), une VM attaquante Parrot OS, et une segmentation du réseau en zones.

## 3. Matériel et organisation

- Ordinateur portable : processeur Ryzen 5 7520U (4 cœurs / 8 threads), **16 Go de RAM**, SSD.
- Le disque `C:` était presque plein : les VMs et les ISO sont rangées sur `D:` (`D:\SOC-Lab\VMs` et `D:\SOC-Lab\ISO`).
- VirtualBox 7.2.24 avec son Extension Pack.
- Avec 16 Go de RAM, on ne peut pas tout lancer en même temps : j'allume les VMs au fur et à mesure des besoins.

## 4. Étapes réalisées

1. **VM `wazuh-server`** : Ubuntu Server 26.04, deux cartes réseau (NAT + réseau privé hôte).
2. **Adresse fixe** sur la carte privée hôte, via netplan :
   ```yaml
   network:
     version: 2
     ethernets:
       enp0s8:
         dhcp4: false
         addresses:
           - 192.168.56.10/24
   ```
   (fichier `/etc/netplan/60-hostonly.yaml`, droits `600`, appliqué avec `sudo netplan try`)
3. **Accès en SSH** depuis PowerShell, ce qui permet le copier-coller que la console VirtualBox n'offre pas sur un serveur sans interface graphique.
4. **Snapshot « Ubuntu propre »** avant d'installer Wazuh.
5. **Installation de Wazuh 5.0.0** (tout-en-un) avec l'assistant officiel :
   ```
   curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
   ```
   Tableau de bord accessible sur `https://192.168.56.10` (avertissement de certificat normal : Wazuh crée sa propre autorité).
6. **Snapshot « Wazuh installé »**.
7. **VM `cible1`** (Ubuntu Server 26.04, serveur SSH installé, adresse `192.168.56.20`) et **agent Wazuh** déployé avec la commande générée par *Deploy new agent* dans le tableau de bord. Résultat : 1 agent actif sur 1.

## 5. Incidents rencontrés et corrections

| Symptôme | Cause | Correction | Leçon |
|---|---|---|---|
| Erreur VirtualBox `VERR_PATH_NOT_FOUND` à l'ajout du réseau, dossier de la VM sur `D:` introuvable | Le dossier de la VM avait disparu | Retirer la VM de la liste, vérifier le gestionnaire de médias, recréer les dossiers et la VM | Vérifier que les chemins existent avant d'incriminer le logiciel |
| Installateur Ubuntu figé sur « Loading essential drivers » pendant plus de 30 minutes | Mémoire de l'hôte saturée (environ 71 %, beaucoup de processus de navigateur) | Fermer les applications lourdes, vérifier les réglages de la VM | La RAM de l'hôte limite tout le lab |
| `apt upgrade` bloqué à 79 % | Étapes de fin d'installation lentes (initramfs, GRUB) sur une VM modeste | Ne pas interrompre, puis arrêt propre via le signal ACPI : la mise à jour s'est terminée correctement | « Bloqué » veut parfois dire « lent » : attendre avant de couper |
| Carte privée hôte sans adresse IPv4 | Pas de serveur DHCP sur ce réseau | Adresse fixe avec netplan | Prévoir des adresses fixes dans un lab |
| `ping` de Windows vers la VM sans réponse | Faute de frappe : j'avais pingué `192.168.50.10` au lieu de `192.168.56.10` | Corriger l'adresse | Relire la commande avant de soupçonner le réseau |
| Installation de Wazuh échouée : `wazuh-indexer could not be started`, avec `Failed with result 'timeout'` | Machine à 3 CPU : l'indexeur (Java) démarre plus lentement que le délai par défaut de systemd. Les journaux montraient 3 min 37 s de CPU en 3 min, un pic de 1,7 Go de mémoire, et `dmesg` ne signalait aucun manque de mémoire | Allonger le délai de démarrage du service, puis relancer l'installation : <br>`sudo mkdir -p /etc/systemd/system/wazuh-indexer.service.d`<br>`sudo tee …/override.conf` avec `[Service]` et `TimeoutStartSec=900`<br>`sudo systemctl daemon-reload` | Lire les journaux avant de changer les ressources : le problème était un délai, pas la RAM |
| Tableau de bord inaccessible le lendemain | Une mise à jour de Windows avait recréé la carte virtuelle VirtualBox : elle s'appelait désormais « Ethernet 3 » avec `192.168.226.1` au lieu de `192.168.56.1` | Remettre `192.168.56.1/24` dans le gestionnaire de réseau de VirtualBox | Après une mise à jour de l'hôte, vérifier d'abord `ipconfig` |

## 6. Dimensionnement

La documentation de Wazuh recommande **4 vCPU, 8 Go de RAM et 120 Go de disque** pour un déploiement tout-en-un jusqu'à 25 agents. J'ai alloué **6 Go de RAM et 3 vCPU** à `wazuh-server`, ce qui est en dessous du minimum recommandé : l'assistant d'installation l'a signalé par un avertissement, mais l'installation a abouti une fois le délai de démarrage allongé. Choix assumé, lié aux 16 Go de RAM de l'hôte.

## 7. Leçons

- Documenter les erreurs est aussi utile que documenter les réussites : chaque incident ci-dessus m'a appris à diagnostiquer avec les journaux plutôt qu'à deviner.
- Les snapshots avant chaque grande étape permettent de revenir en arrière en quelques minutes.
- Un lab sur une seule machine impose des arbitrages de ressources : il faut planifier quelles VMs tournent ensemble.

## 8. Captures

![Les deux VMs dans VirtualBox](../captures/virtualbox-liste-vms.png)
*Les deux machines virtuelles du lab.*

![Les snapshots de sauvegarde](../captures/virtualbox-instantanes.png)
*Les snapshots pris avant les grandes étapes.*

![Tableau de bord Wazuh avec l'agent actif](../captures/wazuh-agent-actif.png)
*Le tableau de bord Wazuh avec 1 agent actif sur 1.*


(Floute tout mot de passe visible, notamment celui de l'administrateur Wazuh.)

## 9. Prochaines étapes

Premiers scénarios de détection (voir writeups 01 et 02), puis OPNsense et Suricata, Parrot OS, et règles de détection personnalisées.
