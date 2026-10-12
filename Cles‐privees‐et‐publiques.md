# Clés privées et publiques

## 1. Principe de la cryptographie asymétrique

SSH peut utiliser la cryptographie asymétrique pour authentifier un utilisateur.

Cette méthode repose sur une paire de clés mathématiquement liées :
- **La clé privée** : elle reste secrète et doit être protégée.
- **La clé publique** : elle peut être communiquée au serveur.

Ces deux clés ont des rôles différents.

## 2. Rôle de la clé privée

La clé privée est conservée sur l'ordinateur du client.

Lors d'une authentification, le client l'utilise pour produire une signature cryptographique prouvant qu'il possède la clé privée correspondante.

La clé privée ne doit jamais être envoyée au serveur.

Il est également possible de protéger cette clé avec une phrase secrète (*passphrase*).

## 3. Rôle de la clé publique

La clé publique est placée sur le serveur dans le fichier :

```text
~/.ssh/authorized_keys