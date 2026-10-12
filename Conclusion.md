# Conclusion

## Bilan du projet

SSH (*Secure Shell*) est un protocole réseau qui permet d'établir une connexion sécurisée entre un client et un serveur.

Il est notamment utilisé pour administrer des machines à distance, exécuter des commandes et transférer des fichiers.

La sécurité de SSH repose sur plusieurs mécanismes :
- L'authentification du serveur et du client.
- L'échange de clés cryptographiques.
- Le chiffrement des communications.
- La vérification de l'intégrité des données.

## Mot de passe ou clé publique ?

L'authentification par mot de passe est simple à utiliser, mais sa sécurité dépend notamment de la robustesse du mot de passe.

L'authentification par clé publique est généralement recommandée pour les accès administratifs lorsqu'elle est correctement configurée. La clé privée doit rester secrète et être protégée.

Il est également important de vérifier l'identité du serveur pour éviter de se connecter à une machine usurpée.

## L'avenir de SSH face à l'informatique quantique

Les futurs ordinateurs quantiques pourraient fragiliser certains algorithmes cryptographiques classiques.

La cryptographie post-quantique vise à protéger les communications contre ces nouvelles capacités de calcul.

Il est donc important de faire évoluer les mécanismes cryptographiques utilisés par SSH, notamment pour l'échange de clés et les signatures numériques.

## Conclusion générale

Ce projet nous a permis de comprendre le fonctionnement du protocole SSH, ses méthodes d'authentification et les principaux enjeux de sa sécurité.

SSH reste un outil essentiel en administration système et en cybersécurité. Cependant, sa sécurité dépend de sa configuration, de la protection des clés et de l'évolution des algorithmes cryptographiques.

## Sources

- [Site officiel OpenSSH](https://www.openssh.org/)
- [Documentation GitHub sur SSH](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh/about-ssh)
- [OpenSSH et cryptographie post-quantique](https://www.openssh.org/pq.html)
- [NIST — Cryptographie post-quantique](https://csrc.nist.gov/projects/post-quantum-cryptography)