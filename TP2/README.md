# TP 2 — Architectures 2-tiers et 3-tiers comparées

Compte rendu et fichiers du TP 2 du module **Applications Client-Serveur et Web (ACSW)** à l'École Supérieure Polytechnique (ESP) de Dakar — DUT 2 Télécommunications et Réseaux (2026-2027).

## Binôme
* **Gueye Serigne Falilou**
* **Diop Cheikh Mamour Insa**

**Enseignant :** Dr Keba Gueye

---

## Objectif du TP

Comparer concrètement deux architectures sur la même application de gestion de scolarité (base MariaDB `scolarite` mise en place au TP 1) :
* **Architecture 2-tiers (client lourd)** : un script Python (`client_lourd.py`) exécuté sur le poste client qui se connecte directement à la base de données.
* **Architecture 3-tiers (application web)** : une application PHP hébergée sur un serveur Apache intermédiaire, consultée depuis un simple navigateur web.

La comparaison porte sur le déploiement, la mise à jour d'une règle métier, le volume de données échangé sur le réseau et la sécurité.

---

## Environnement utilisé

> **Note :** Notre poste hôte tourne sous **Ubuntu** (et non Windows). Les commandes côté client ont donc été lancées dans un terminal Linux (`python3`, `python3-pymysql`, `curl`).

Les machines communiquent sur le réseau `192.168.56.0/24` :

| Machine | Adresse IP | Rôle |
| :--- | :--- | :--- |
| **Hôte Ubuntu** | `192.168.56.1` | Poste client principal (`client_lourd.py` en 2-tiers, navigateur et `curl` en 3-tiers) |
| **VM1 (Linux)** | `192.168.56.11` | Serveur de base de données MariaDB (port `3306`) |
| **VM2 (Linux)** | `192.168.56.12` | 2e client en 2-tiers, puis serveur d'application Apache + PHP (port `80`) en 3-tiers |

---

## Partie 1 — L'application en 2-tiers (client lourd)

### Q1. Localisation des trois couches dans `client_lourd.py` et machine d'exécution
Dans le code source de `client_lourd.py`, les trois couches logiques sont regroupées dans le même fichier et parfois mélangées au sein des mêmes fonctions :

* **Présentation :** l'affichage de la bannière et du menu, les saisies clavier avec `input()` et la mise en forme des résultats avec `print()`. On la retrouve à la ligne 28 (constante `VERSION`), aux lignes 53-54 (affichage de la liste des étudiants), aux lignes 61, 63, 69 et 73 (affichage du relevé de notes et de la décision), aux lignes 89-91 et 93 (affichage du top 10, du volume transféré et du nombre d'admis), ainsi qu'aux lignes 97, 101 et 104-113 (menu principal et interaction dans `main()`).
* **Logique métier :** les règles de calcul et de validation de la scolarité. Elle correspond à la ligne 29 (`SEUIL_VALIDATION = 10.0`), aux lignes 39-42 (fonction `moyenne()` qui calcule la moyenne pondérée par les crédits), aux lignes 71-72 (calcul de la moyenne et décision « VALIDÉ » ou « NON VALIDÉ » dans `releve()`), ainsi qu'aux lignes 85-88 et 92 (regroupement des notes par étudiant, tri décroissant du classement et décompte des admis dans `classement()`).
* **Accès aux données :** les paramètres de connexion et toute la communication avec MariaDB via `pymysql`. On la trouve aux lignes 22-26 (`SERVEUR_BDD`, `PORT_BDD`, `UTILISATEUR`, `MOT_DE_PASSE` et `BASE`), aux lignes 33-36 (fonction `connexion()` avec `pymysql.connect()`), aux lignes 45-48 (requête `SHOW SESSION STATUS` dans `octets_recus()`), aux lignes 52-53 (`SELECT` et `fetchall()` dans `lister_etudiants()`), aux lignes 58-59 et 64-68 (requêtes `SELECT`, `fetchone()` et `fetchall()` dans `releve()`), aux lignes 80-82 (rapatriement de toutes les notes dans `classement()`) et aux lignes 98-102 (ouverture de la connexion et du curseur dans `main()`).

Toutes ces lignes s'exécutent entièrement sur le poste client (notre hôte Ubuntu ou VM2). Le serveur de base de données VM1 ne fait que stocker les données, exécuter les requêtes SQL reçues et renvoyer les lignes brutes au programme client.

### Q2. Informations obtenues sur le SGBD et risques hors programme
Un étudiant qui lit `client_lourd.py` voit en clair l'adresse IP du serveur MariaDB (`192.168.56.11`), le port (`3306`), le nom de la base (`scolarite`), ainsi que le nom d'utilisateur et le mot de passe du compte de connexion. En dehors du programme, il peut réutiliser ces identifiants avec un client SQL classique (comme au TP 1 ou avec un petit script Python) pour se connecter directement à la base, consulter toutes les tables autorisées pour ce compte (les notes des autres étudiants par exemple) et contourner les limites de l'interface prévue.

### Q3. Installations nécessaires pour 300 postes d'une salle informatique
Pour déployer cette version 2-tiers sur 300 postes, il faudrait installer sur chaque ordinateur Python 3, la bibliothèque `pymysql` et copier le script `client_lourd.py` correctement configuré. Il faudrait aussi autoriser l'accès au port `3306` de VM1 pour tous ces postes. Cela demande beaucoup de temps au déploiement.

---

## Partie 2 — La même application en 3-tiers

### Q4. Comparaison de la moyenne de `ESP260001` et du nombre d'admis
Oui, les deux architectures affichent exactement les mêmes résultats : `ESP260001` a une moyenne de **10,75 / 20** et on compte **18 admis** au total. C'est indispensable pour l'expérience car on doit comparer deux architectures sur la même application fonctionnelle ; ainsi, toute différence observée ensuite (déploiement, trafic, sécurité) dépend uniquement de l'architecture choisie.

### Q5. Installations nécessaires sur le poste Ubuntu en 3-tiers (comparaison avec Q3)
Nous n'avons rien eu à installer sur le poste client Ubuntu : un simple navigateur web déjà présent sur le système suffit. Par rapport à Q3 (où il fallait installer Python, `pymysql` et le script sur 300 postes), le 3-tiers supprime tout déploiement côté client et fonctionne quel que soit le système d'exploitation (Ubuntu, Windows ou macOS).

### Q6. Résultat de la requête sur `inc/config.php` et protection du mot de passe
La requête `curl -i` renvoie un code `HTTP 200 OK` avec un corps vide (`Content-Length: 0`). Le mot de passe n'est jamais envoyé au navigateur parce qu'Apache fait exécuter les fichiers `.php` côté serveur par l'interpréteur PHP avant de répondre. Comme `config.php` ne fait que déclarer des constantes ou variables sans rien afficher (pas d'instruction `echo`), la sortie envoyée au client est vide et les identifiants restent sur VM2.

### Q7. Nombre de comptes MariaDB en 3-tiers et en 2-tiers
En 3-tiers, un seul compte MariaDB (`app_scolarite@192.168.56.12`) suffit quel que soit le nombre d'utilisateurs finaux, car seul le serveur d'application VM2 se connecte au SGBD. En 2-tiers, comme chaque poste se connecte directement à la base, il faut soit créer un compte MariaDB par utilisateur (difficile à gérer sur des centaines de personnes), soit partager un compte commun accessible depuis tout le réseau (ce qui pose un sérieux problème de sécurité).

### Q8. Contenu du code source de la page (`Ctrl+U`)
Dans le code source affiché par le navigateur, il n'y a aucune trace de requête SQL, de code PHP ni de formule de calcul. Le navigateur reçoit uniquement du HTML (et du CSS) généré par VM2, contenant déjà les valeurs finales calculées par VM2.

---

## Partie 3 — Faire évoluer une règle métier

### Q9. Décision pour `ESP260011` et nombre d'admis en 2-tiers ; conséquences
En 2-tiers, nous avons relevé :
* **Sur le poste Ubuntu (v1.0) :** `ESP260011` est **VALIDÉ**, pour un total de **18 admis**.
* **Sur VM2 (v1.1) :** `ESP260011` est **NON VALIDÉ**, pour un total de **16 admis**.

On constate que deux postes branchés sur la même base donnent des résultats contradictoires. Pour un service de scolarité, c'est très grave : un secrétariat qui n'a pas mis à jour son poste pourrait délivrer des attestations de réussite à des étudiants ajournés ou publier de mauvais résultats.

### Q10. Nombre de fichiers/machines modifiés en 3-tiers et mise à jour des utilisateurs
En 3-tiers, nous avons modifié un seul fichier (`/var/www/html/scolarite/inc/metier.php`) sur une seule machine (VM2). Tous les utilisateurs (le poste Ubuntu, VM2 et tout autre client) ont bénéficié de la nouvelle règle immédiatement, dès le rechargement de la page dans leur navigateur.

### Q11. Endroit où intervenir pour la règle éliminatoire dans chaque cas
Dans `client_lourd.py` (2-tiers), la moyenne est calculée en Python : il a fallu modifier les fonctions Python du relevé et du classement, puis penser à déployer ce fichier sur tous les postes clients. Dans `metier.php` (3-tiers), la moyenne est calculée côté SGBD via SQL (`SUM(...)/SUM(...)`) : nous sommes intervenus uniquement dans `inc/metier.php` sur VM2 (en vérifiant la note minimale par étudiant dans la requête SQL ou dans la fonction PHP de décision) pour mettre à jour le relevé et le classement d'un seul coup.

---

## Partie 4 — Volume de données et réseau

### Q12. Origine de l'écart de volume et impact sur 10 Mbit/s ou connexion mobile
L'écart de volume s'explique par le fait qu'en 2-tiers le client lourd télécharge toutes les 120 000 lignes de notes sur le réseau pour faire les calculs et le tri en local. En 3-tiers, MariaDB (VM1) calcule directement les moyennes et le classement côté serveur, PHP (VM2) met en forme le résultat, et le navigateur sur Ubuntu ne reçoit qu'une petite page HTML.

Avec 300 postes sur une liaison à 10 Mbit/s (environ 1,25 Mo/s), le 2-tiers saturerait rapidement le réseau dès que plusieurs utilisateurs demandent le classement en même temps. Sur une connexion mobile, le chargement serait très lent et consommerait beaucoup de forfait data, alors que la version 3-tiers reste légère et fluide.

### Q13. Rôle de `Bytes_sent` et pertinence de la mesure
`Bytes_sent` est un compteur interne de MariaDB qui indique le nombre total d'octets envoyés par le serveur au client sur la connexion en cours. En soustrayant la valeur relevée avant la requête à celle relevée après, on mesure exactement le volume réellement transféré sur le réseau par MariaDB pour répondre à cette requête. C'est une mesure fiable car elle vient directement du serveur et reflète le trafic effectif.

---

## Partie 5 — Sécurité : fermer l'accès direct à la base

### Q14. Comportement de chaque architecture et impossibilité en 2-tiers
Une fois le pare-feu activé, `client_lourd.py` sur Ubuntu ne parvient plus à se connecter à MariaDB (connexion bloquée / timeout), alors que l'application web 3-tiers continue de fonctionner normalement dans le navigateur. En effet, le navigateur passe par VM2 sur le port 80, et seul VM2 interroge VM1 sur le port 3306. On ne peut pas appliquer ce filtrage en 2-tiers puisque tous les postes clients ont justement besoin d'accéder directement au port 3306.

### Q15. Deux autres risques du client lourd et protection apportée par le 3-tiers
* **Premier risque :** les paramètres et identifiants de la base de données sont présents sur le poste de l'utilisateur dans le programme client. En 3-tiers, ils sont stockés uniquement dans `inc/config.php` sur le serveur d'application et restent invisibles côté client.
* **Deuxième risque :** un utilisateur peut modifier le code du client lourd pour contourner une règle de gestion ou exécuter ses propres requêtes SQL. En 3-tiers, les requêtes SQL et les règles métier s'exécutent côté serveur sur VM2, hors d'accès de l'utilisateur.

---

## Conclusion

### Q16. Conditions d'acceptabilité du 2-tiers et choix du 3-tiers pour l'université
L'architecture 2-tiers reste acceptable dans des cas précis : peu de postes clients à maintenir, réseau local privé non exposé sur Internet, utilisateurs de confiance ayant un accès contrôlé (par exemple un outil d'administration de base de données, une caisse de boutique ou un poste de saisie en laboratoire) et volume de données modéré.

Pour un service de scolarité utilisé par toute une université (étudiants, enseignants et administration sur des centaines de machines variées sous Ubuntu, Windows ou smartphones), l'architecture 3-tiers est indispensable. Elle évite tout déploiement sur les postes clients, assure que tous les utilisateurs appliquent exactement les mêmes règles pédagogiques au même moment, réduit fortement la bande passante utilisée et permet surtout d'isoler la base de données derrière un pare-feu sans jamais exposer ses accès aux utilisateurs.%
