# Writeup 02 : création et suppression d'un compte sur la cible

**Statut : en cours.** Les événements sont collectés ; la partie détection reste à analyser (section 5).

## 1. Objectif

Valider la chaîne de détection avec un scénario simple et classique : la création d'un compte local, l'ajout de ce compte au groupe d'administration, puis sa suppression. Je veux savoir si Wazuh transforme ces actions en résultats exploitables.

## 2. Environnement (lab isolé, mes propres machines)

| Rôle | Machine | Détail |
|---|---|---|
| SIEM | `wazuh-server` | Ubuntu Server 26.04, Wazuh 5.0.0, 192.168.56.10 |
| Cible | `cible1` | Ubuntu Server 26.04, agent Wazuh 5.0.0, 192.168.56.20 |

## 3. Scénario

Sur `cible1`, avec un compte administrateur :

1. création d'un utilisateur de test, `testlab` ;
2. ajout de cet utilisateur au groupe `sudo` ;
3. suppression de l'utilisateur et de son dossier personnel.

Techniques MITRE ATT&CK concernées :
- **T1136.001** : Create Account (Local Account)
- **T1098** : Account Manipulation (ajout à un groupe privilégié)

## 4. Ce que j'ai vu

- Dans **Discover**, une recherche sur `testlab` renvoie des événements de `cible1` : **la collecte fonctionne** pour ce type d'action.


## 5. Analyse et règle de détection

**À COMPLÉTER**

## 6. Leçons

- Comparer ce qui est collecté avec ce qui est détecté permet de repérer les trous de couverture.
- Une action d'administration légitime et une attaque produisent les mêmes traces : c'est le contexte (qui, quand, depuis où) qui permet de les distinguer.

## 7. Captures
**A VENIR**
- `captures/creation-compte-terminal.png` : les commandes exécutées
- `captures/discover-testlab.png` : les événements `testlab` dans Discover
- `captures/mitre-findings-apres.png` : l'onglet Findings après le test
