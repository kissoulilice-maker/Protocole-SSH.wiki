# Authentification SSH

## 1. Qu'est-ce que l'authentification ?

L'authentification permet au serveur de vérifier l'identité d'un utilisateur avant de lui accorder l'accès.

SSH prend en charge plusieurs méthodes d'authentification, notamment le mot de passe et la clé publique.

## 2. Authentification par mot de passe

Avec cette méthode, l'utilisateur fournit son nom de compte et son mot de passe.

Le serveur vérifie les informations reçues et décide d'accepter ou de refuser la connexion.

### Avantages

- Facile à comprendre.
- Simple à mettre en place.
- Ne nécessite pas de générer une paire de clés.

### Inconvénients

- Un mot de passe faible peut être deviné.
- Les tentatives répétées peuvent représenter un risque si le serveur est mal protégé.
- Le mot de passe peut être réutilisé sur plusieurs services.

Le chiffrement SSH protège le mot de passe pendant son transport, mais il ne rend pas un mot de passe faible plus difficile à deviner.

## 3. Authentification par clé publique

Cette méthode utilise une paire de clés :
- une clé privée conservée par le client ;
- une clé publique enregistrée sur le serveur.

Le client prouve qu'il possède la clé privée en signant des données liées à la connexion. Le serveur vérifie cette signature avec la clé publique.

### Avantages

- La clé privée n'est pas transmise au serveur.
- La méthode peut résister aux attaques par devinettes de mots de passe.
- Elle facilite l'automatisation des connexions.

### Inconvénients

- La configuration demande quelques étapes supplémentaires.
- Une clé privée volée et insuffisamment protégée peut être utilisée par un tiers.
- Les clés et les accès doivent être gérés correctement.

## 4. Comparaison

| Critère | Mot de passe | Clé publique |
|---|---|---|
| Facilité de mise en place | Simple | Demande une configuration |
| Secret utilisé | Mot de passe | Clé privée |
| Résistance aux devinettes | Dépend de la qualité du mot de passe | Pas fondée sur un mot de passe de connexion |
| Protection du secret | Dépend notamment du mot de passe et de son stockage | La clé privée doit rester protégée |
| Gestion | Mots de passe à gérer | Clés à gérer et à révoquer |

## 5. Quelle méthode choisir ?

Pour un accès administrateur régulier, l'authentification par clé publique est généralement recommandée lorsqu'elle est correctement configurée.

Il est conseillé de protéger la clé privée avec une phrase secrète et de limiter les comptes autorisés à se connecter.

Le mot de passe peut rester utile selon les besoins, mais les règles de sécurité du serveur doivent être adaptées.

## Conclusion

Les deux méthodes peuvent être utilisées dans SSH. La sécurité dépend de leur configuration, de la protection des secrets et des règles d'accès appliquées sur le serveur.

## Sources

- [Documentation OpenSSH](https://www.openssh.org/)
- [Documentation GitHub sur l'authentification SSH](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/about-ssh)