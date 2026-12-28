# Writeup 01 : échecs de connexion SSH, collectés mais pas détectés

**Statut : en cours.** L'observation est terminée, la règle de détection personnalisée reste à écrire (section 5).

## 1. Objectif

Vérifier que mon mini-SOC voit une activité suspecte classique : des échecs de connexion SSH répétés contre une machine surveillée, et mesurer ce que Wazuh en fait avec ses règles par défaut.

## 2. Environnement (lab isolé, mes propres machines)

| Rôle | Machine | Détail |
|---|---|---|
| SIEM | `wazuh-server` | Ubuntu Server 26.04, Wazuh 5.0.0 (installation all-in-one), 192.168.56.10 |
| Cible | `cible1` | Ubuntu Server 26.04, agent Wazuh 5.0.0, 192.168.56.20 |
| Source des tentatives | PC hôte Windows | client OpenSSH, 192.168.56.1 (Parrot OS pas encore en place) |
| Réseau | VirtualBox, réseau privé hôte | 192.168.56.0/24 |

## 3. Scénario

Depuis PowerShell, j'ai lancé 4 connexions SSH vers `cible1` avec un nom d'utilisateur qui n'existe pas, en saisissant un mauvais mot de passe 3 fois à chaque session, soit environ 12 échecs. Côté client, chaque session se termine par `Permission denied (publickey,password)`.

- Technique MITRE ATT&CK visée : **T1110.001**, Brute Force : Password Guessing.
- Limite : ce sont des essais manuels, à faible cadence. Ce n'est pas un vrai outil de brute force. Le scénario avec Parrot OS et un outil dédié viendra plus tard.

## 4. Ce que j'ai vu

1. **Agent connecté** : le tableau de bord indique 1 agent actif sur 1.
2. **Les échecs sont collectés.** Dans Discover, on retrouve des événements de `cible1` lus depuis `journald`. Exemple de message :
   `PAM 2 more authentication failures; logname= uid=0 euid=0 tty=ssh ruser= rhost=192.168.56.1`
   avec `process.name: sshd-session` et `event.type: info`. L'adresse source des tentatives (`rhost`) est bien visible.
3. **Mais aucune détection MITRE pour ces échecs.** Dans le module MITRE ATT&CK, aucune tactique *Credential Access* ni technique *Brute Force*. Les seuls résultats (onglet Findings) sont deux événements de niveau *informational* de la veille : « System service started… » et « System service stopped… » (techniques Create or Modify System Process et Service Stop). Ils correspondent à l'installation de l'agent, pas à mes tentatives SSH.

**Constat : collecté, mais pas détecté.**

## 5. Analyse et règle de détection

**Règle par défaut examinée** : « Failed authentication attempt » (intégration `normalized-authentication`, niveau Low, espace Standard, statut stable). D'après sa définition YAML, elle s'applique uniquement si l'événement normalisé contient :

- `event.action: authentication-failure`
- `event.category: authentication`
- `event.kind: event`

et **s'il n'y a pas de** `user.name`. Une règle « sœur » traite le cas où le nom d'utilisateur est connu.

**Hypothèse à vérifier** : les lignes SSH ne sont pas normalisées par le décodeur avec ces champs, donc la règle ne peut pas s'appliquer. L'événement que j'ai examiné n'avait que `event.type: info`.

**À COMPLÉTER**
- [ ] Ouvrir un événement contenant `Failed password` / `Invalid user` et noter ses champs `event.action`, `event.category`, `event.outcome`, `user.name`.
- [ ] Tester la même ligne dans *Ruleset management → Log test* (décodage et règle appliquée).
- [ ] Écrire la règle personnalisée (espace *Custom*) : conditions, niveau, mapping MITRE T1110.
- [ ] Rejouer le scénario et confirmer que le résultat apparaît dans Findings.

## 6. Leçons

- **Collecter n'est pas détecter.** Les journaux étaient bien là, la détection non.
- Les règles par défaut reposent sur des champs normalisés par les décodeurs : si la normalisation ne correspond pas, la règle ne se déclenche pas.
- Il faut vérifier chaque maillon de la chaîne : agent → collecte → décodage → règle → résultat.
- Tester avec un scénario contrôlé révèle des trous de détection qu'une simple installation ne montre pas.

## 7. Captures

- `captures/ssh-echecs-powershell.png` : les tentatives SSH côté client
- `captures/discover-evenement-ssh.png` : l'événement collecté dans Discover
- `captures/mitre-findings-avant.png` : l'onglet Findings avant la règle
