# Fonctionnement du protocole SSH

## 1. Présentation

SSH (*Secure Shell*) est un protocole réseau permettant de se connecter à un serveur distant de manière sécurisée.

Il permet :
- D'administrer un serveur à distance.
- D'exécuter des commandes.
- De transférer des fichiers.
- De chiffrer les communications.
- D'authentifier les utilisateurs.

Le port utilisé par défaut est le port TCP `22`.

## 2. Les éléments du système

| Élément | Description |
|---|---|
| Client SSH | Ordinateur qui demande la connexion |
| Serveur SSH | Machine distante qui reçoit la demande |
| `sshd` | Service SSH côté serveur |
| Clé privée utilisateur | Permet au client de produire une preuve cryptographique |
| Clé publique utilisateur | Permet au serveur de vérifier cette preuve |
| Clé d'hôte | Permet au client de vérifier l'identité du serveur |
| Chiffrement | Protège les communications |

## 3. Étapes de connexion

1. Le client contacte le serveur sur le port TCP 22.
2. Le client et le serveur négocient les algorithmes cryptographiques.
3. Ils effectuent un échange de clés pour établir un secret partagé.
4. Le client vérifie l'identité du serveur.
5. Un canal chiffré est établi.
6. Le client s'authentifie par mot de passe ou par clé publique.
7. Le serveur autorise ou refuse l'accès.

## 4. Schéma de fonctionnement SSH

Le schéma suivant représente les échanges entre le client et le serveur, les clés cryptographiques et les différentes étapes de connexion.

![Schéma de fonctionnement SSH](ssh-connexion.svg)

**Fichier image :** `ssh-connexion.svg`

Le fichier SVG doit être ajouté au dépôt Wiki pour que l'image s'affiche avec ce chemin relatif.

## 5. Explication du schéma

### Étape 1 : demande de connexion

Le client contacte le serveur distant.

Exemple :

```bash
ssh utilisateur@192.168.1.100
```

- `ssh` : programme client.
- `utilisateur` : nom du compte distant.
- `192.168.1.100` : adresse IP du serveur.

### Étape 2 : négociation cryptographique

Le client et le serveur choisissent les algorithmes compatibles et effectuent un échange de clés.

Cet échange permet d'établir un secret partagé utilisé pour protéger la session.

### Étape 3 : vérification du serveur

Le client vérifie l'identité du serveur grâce à sa clé d'hôte.

Lors d'une première connexion, il faut vérifier l'empreinte de cette clé par un moyen fiable.

### Étape 4 : authentification du client

Deux méthodes principales sont possibles :

- **Mot de passe :** le serveur vérifie le secret fourni par l'utilisateur.
- **Clé publique :** le client prouve qu'il possède la clé privée correspondant à une clé publique autorisée.

La clé privée n'est jamais transmise au serveur.

### Étape 5 : autorisation

Si l'authentification réussit et que le compte possède les droits nécessaires, l'accès est autorisé.

Dans le cas contraire, la connexion est refusée.

## 6. Les clés privées et publiques

L'authentification par clé publique utilise une paire de clés cryptographiques.

- **Clé privée :** conservée secrètement sur le client.
- **Clé publique :** enregistrée sur le serveur dans le fichier `~/.ssh/authorized_keys`.

Le client utilise sa clé privée pour produire une preuve cryptographique. Le serveur utilise la clé publique correspondante pour vérifier cette preuve.

La clé privée ne doit jamais être partagée ni publiée sur GitHub.

### Génération d'une paire de clés

```bash
ssh-keygen -t ed25519
```

Il est recommandé de protéger la clé privée avec une phrase secrète.

### Installation de la clé publique

```bash
ssh-copy-id utilisateur@192.168.1.100
```

Cette commande nécessite un accès autorisé au serveur et un environnement compatible.

## 7. Communication après la connexion

Une fois la connexion établie, le client peut :

- Exécuter des commandes à distance.
- Administrer le serveur.
- Transférer des fichiers avec SFTP ou SCP.

Les données sont protégées par les mécanismes de chiffrement et d'intégrité de SSH.

## 8. Vérification de la connexion

Afficher les détails d'une connexion :

```bash
ssh -v utilisateur@192.168.1.100
```

Afficher les algorithmes d'échange de clés disponibles :

```bash
ssh -Q kex
```

La présence d'un algorithme dans la liste ne signifie pas qu'il est utilisé pendant la connexion.

## 9. Conclusion

SSH permet d'administrer un serveur distant de manière sécurisée.

La sécurité repose sur plusieurs mécanismes complémentaires :

- La vérification de l'identité du serveur.
- L'échange de clés cryptographiques.
- Le chiffrement des communications.
- L'authentification du client.
- La gestion des autorisations.

Une configuration correcte de ces mécanismes est indispensable pour limiter les risques d'accès non autorisé.

## Sources

- [Documentation officielle OpenSSH](https://www.openssh.org/manual.html)
- [Spécifications du protocole SSH](https://www.openssh.org/specs.html)
- [Cryptographie post-quantique dans OpenSSH](https://www.openssh.org/pq.html)