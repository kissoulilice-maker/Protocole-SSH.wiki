# SSH et informatique quantique

## 1. Pourquoi l'informatique quantique pose-t-elle une question de sécurité ?

Les ordinateurs quantiques pourraient, s'ils deviennent suffisamment puissants et fiables, fragiliser certains algorithmes cryptographiques actuellement utilisés.

Cela ne signifie pas que tous les mécanismes de sécurité de SSH seront cassés de la même manière.

Il faut distinguer l'échange de clés, les signatures numériques et le chiffrement des données.

## 2. Les échanges de clés

Au début d'une connexion SSH, le client et le serveur utilisent un mécanisme d'échange de clés pour établir un secret commun.

Ce secret sert ensuite à créer les clés utilisées pour chiffrer les communications.

Des mécanismes classiques comme X25519 pourraient être vulnérables à un ordinateur quantique suffisamment puissant utilisant l'algorithme de Shor.

Un attaquant pourrait également enregistrer aujourd'hui des communications chiffrées dans l'espoir de les déchiffrer plus tard. Ce risque est appelé « collecter maintenant, déchiffrer plus tard ».

## 3. Les signatures numériques

Les signatures numériques servent notamment à vérifier l'authenticité des clés d'hôte et à authentifier les utilisateurs.

Des algorithmes classiques comme RSA, ECDSA et Ed25519 reposent sur des problèmes mathématiques qui pourraient être fragilisés par l'algorithme de Shor exécuté sur un ordinateur quantique suffisamment puissant.

Il faut donc distinguer la protection des échanges de données de la sécurité des signatures utilisées pour prouver une identité.

## 4. Le chiffrement symétrique

Après l'établissement de la connexion, SSH utilise des clés symétriques pour chiffrer les données.

L'algorithme de Grover pourrait accélérer certaines recherches exhaustives, mais son effet est différent de celui de l'algorithme de Shor sur les systèmes à clé publique.

Le chiffrement symétrique ne devient donc pas automatiquement inutilisable avec l'arrivée des ordinateurs quantiques.

## 5. La cryptographie post-quantique

La cryptographie post-quantique cherche à concevoir des mécanismes capables de résister aux attaques classiques et aux attaques quantiques connues.

OpenSSH prend en charge des mécanismes hybrides d'échange de clés, notamment :

- `sntrup761x25519-sha512`
- `mlkem768x25519-sha256`

La disponibilité et le choix de ces algorithmes dépendent des versions du client et du serveur.

Un échange de clés post-quantique ne signifie pas que tous les éléments cryptographiques de la connexion sont post-quantiques. L'authentification et les signatures doivent également être considérées séparément.

## 6. Vérifier les algorithmes disponibles

Pour afficher les mécanismes d'échange de clés pris en charge par le client OpenSSH :

```bash
ssh -Q kex