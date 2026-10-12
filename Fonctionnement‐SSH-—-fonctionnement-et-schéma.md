# Fonctionnement du protocole SSH

## 1. Définition

SSH (*Secure Shell*) est un protocole réseau permettant de se connecter à un ordinateur distant de manière sécurisée.

Il permet d'administrer des serveurs, d'exécuter des commandes à distance et de transférer des fichiers.

Le port utilisé par défaut est le port TCP `22`.

## 2. Les éléments du système

| Élément | Rôle |
|---|---|
| Client SSH | Ordinateur qui demande la connexion |
| Serveur SSH | Machine distante qui reçoit la demande |
| `sshd` | Service SSH exécuté côté serveur |
| Clé privée | Permet au client de prouver son identité |
| Clé publique | Permet de vérifier cette preuve |
| Clé d'hôte | Permet de vérifier l'identité du serveur |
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

Le schéma SVG représente les échanges entre le client et le serveur.

![Schéma de fonctionnement SSH](ssh-connexion.svg)

Le fichier `ssh-connexion.svg` doit être présent dans le dépôt Wiki pour que cette image s'affiche avec ce chemin relatif.

## 5. Explication du schéma

### Étape 1 : demande de connexion

Le client lance une commande SSH pour contacter le serveur.

```bash
ssh utilisateur@192.168.1.100
```

- `ssh` : programme client.
- `utilisateur` : nom du compte distant.
- `192.168.1.100` : adresse IP du serveur.

### Étape 2 : négociation cryptographique

Le client et le serveur choisissent les algorithmes compatibles et réalisent un échange de clés.

### Étape 3 : vérification du serveur

Le client vérifie la clé d'hôte du serveur. Lors d'une première connexion, son empreinte doit être vérifiée par un moyen fiable.

### Étape 4 : authentification du client

Deux méthodes courantes sont possibles :

- **Mot de passe :** le serveur vérifie le secret fourni par l'utilisateur.
- **Clé publique :** le client prouve qu'il possède la clé privée correspondant à une clé publique autorisée.

La clé privée n'est pas envoyée au serveur.

### Étape 5 : autorisation

Si l'authentification réussit et que le compte est autorisé, le serveur ouvre une session distante.

Sinon, l'accès est refusé.

## 6. Communication après la connexion

Une fois la session établie, le client peut exécuter des commandes à distance.

Les données circulent dans le canal chiffré. SSH permet également le transfert de fichiers avec SFTP ou SCP.

## 7. Vérification de la connexion

Afficher les détails d'une connexion :

```bash
ssh -v utilisateur@192.168.1.100
```

Afficher les algorithmes d'échange de clés disponibles :

```bash
ssh -Q kex
```

La liste des algorithmes disponibles ne signifie pas qu'ils sont tous utilisés pendant la connexion.

## 8. Conclusion

SSH permet d'administrer un serveur distant en protégeant les communications.

Sa sécurité repose sur la vérification de l'identité du serveur, l'échange de clés, le chiffrement et l'authentification du client.

## Sources

- [Documentation officielle OpenSSH](https://www.openssh.org/manual.html)
- [Spécifications du protocole SSH](https://www.openssh.org/specs.html)