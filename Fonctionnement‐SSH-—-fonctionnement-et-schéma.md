# Fonctionnement du protocole SSH

## 1. Présentation

SSH signifie **Secure Shell**. C'est un protocole réseau permettant de se connecter à un serveur distant de manière sécurisée.

Il permet :
- D'administrer un serveur à distance.
- D'exécuter des commandes.
- De transférer des fichiers.
- De chiffrer les communications.
- D'authentifier les utilisateurs.

SSH utilise généralement le port TCP `22`.

## 2. Les éléments du système

| Élément | Rôle |
|---|---|
| Client SSH | Ordinateur qui demande la connexion |
| Serveur SSH | Machine distante qui reçoit la demande |
| `sshd` | Service SSH côté serveur |
| Clé privée utilisateur | Permet au client de prouver son identité |
| Clé publique utilisateur | Permet de vérifier cette preuve |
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

![Schéma de fonctionnement SSH](https://raw.githubusercontent.com/TON-PSEUDO/TON-DEPOT/main/ssh-connexion.svg)

## 5. Explication du schéma

### Étape 1 : demande de connexion

Le client contacte le serveur distant à l'aide d'une commande SSH.

Exemple :

```bash
ssh utilisateur@192.168.1.100
```

- `ssh` : programme client.
- `utilisateur` : nom du compte distant.
- `192.168.1.100` : adresse IP du serveur.

### Étape 2 : négociation cryptographique

Le client et le serveur choisissent des algorithmes compatibles et réalisent un échange de clés.

Cet échange permet d'établir un secret partagé utilisé pour protéger la session.

### Étape 3 : vérification du serveur

Le client vérifie l'identité du serveur grâce à sa clé d'hôte.

Lors d'une première connexion, il faut vérifier l'empreinte de cette clé par un moyen fiable.

### Étape 4 : authentification du client

Deux méthodes principales sont possibles :

- **Mot de passe :** le serveur vérifie le secret fourni par l'utilisateur.
- **Clé publique :** le client prouve qu'il possède la clé privée correspondant à une clé publique autorisée.

La clé privée n'est pas envoyée au serveur.

### Étape 5 : autorisation

Si l'authentification réussit et que le compte possède les droits nécessaires, l'accès est autorisé.

Dans le cas contraire, l'accès est refusé.

## 6. Fonctionnement des clés privées et publiques

L'authentification par clé publique utilise une paire de clés cryptographiques.

- **Clé privée :** conservée secrètement sur le client.
- **Clé publique :** enregistrée sur le serveur dans le fichier `~/.ssh/authorized_keys`.

Le client utilise sa clé privée pour produire une preuve cryptographique. Le serveur vérifie cette preuve avec la clé publique correspondante.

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

Une fois la session établie, le client peut :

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

La présence d'un algorithme dans la liste ne signifie pas qu'il a été utilisé pendant la connexion.

## 9. Conclusion

SSH permet d'administrer un serveur distant de manière sécurisée.

Sa sécurité repose sur plusieurs mécanismes complémentaires :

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