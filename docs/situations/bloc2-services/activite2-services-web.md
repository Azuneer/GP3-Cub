# Activité 2 : Mise en place d’un service Web au sein d’une agence de l’entreprise CUB

> :bust_in_silhouette: **Fiche rédigée par** : GADONNAUD Ewen  
> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Octobre 2026

![Logo CUB](../../assets/logo_cub.png){ width="150" }

---

## 1. Contexte et objectifs

À la suite de la mise en place du service DNS de l’agence Californie, l’entreprise CUB souhaite héberger ses propres sites web. L’objectif de cette activité est de proposer un site vitrine sous WordPress et un outil de diagnostic réseau accessible depuis un navigateur, réservé au service informatique.

Dans le binôme, je prends en charge le serveur **web0**. Les deux sites associés sont donc **www0.californie.cub.sioplc.fr** et **scanner0.californie.cub.sioplc.fr**. Ils sont hébergés sur le même serveur, mais utilisent deux hôtes virtuels Apache distincts.

L’accès au scanner doit respecter deux conditions simultanées : provenir du VLAN Admin et présenter un identifiant ainsi qu’un mot de passe valides. Le VLAN client ne doit pas pouvoir consulter ce site.

## 2. Architecture et paramètres retenus

Le serveur web est placé dans la DMZ. L’environnement demandé par le sujet est une machine Debian 13 hébergée sur Proxmox, avec Apache 2, PHP 8 et MariaDB pour constituer une pile LAMP. Apache traite les requêtes HTTP, PHP exécute les pages dynamiques et MariaDB stocke les données de WordPress.

| Élément                                     | Valeur                              |
| ------------------------------------------- | ----------------------------------- |
| Agence                                      | Californie                          |
| Zone DNS                                    | `californie.cub.sioplc.fr`          |
| Serveur web                                 | `web0`                              |
| Adresse du serveur                          | `192.36.3.20/24`                    |
| Passerelle                                  | `192.36.3.254`                      |
| Service web                                 | Apache 2, HTTP sur le port 80       |
| Site WordPress                              | `www0.californie.cub.sioplc.fr`     |
| Racine WordPress                            | `/var/www/html`                     |
| Site scanner                                | `scanner0.californie.cub.sioplc.fr` |
| Racine scanner                              | `/var/www/html/scanner`             |
| Réseau autorisé pour le scanner             | VLAN Admin : `192.168.3.192/28`     |
| Réseau client utilisé pour le test de refus | `192.168.3.128/26`                  |

Le réseau Admin utilise le masque `255.255.255.240`. Ses adresses hôtes vont de `192.168.3.193` à `192.168.3.206`.

Le principe de fonctionnement est le suivant : le poste client résout le nom du site grâce au DNS, contacte le serveur `192.36.3.20`, puis Apache sélectionne le VirtualHost correspondant au nom demandé dans l’en-tête HTTP `Host`. Le DNS permet de trouver le serveur ; le VirtualHost permet de sélectionner le site.

**Périmètre des preuves :** les captures ci-dessous documentent la configuration web, le DNS et les contrôles d’accès. La mise à jour du schéma logique et de la maquette Packet Tracer, également demandée dans le sujet, n’est pas documentée ici par une capture.

## 3. Mise en service de WordPress

### 3.1. Environnement PHP

Pour installer la pile LAMP et WordPress, je me suis basé sur les deux articles IT-Connect suivants :

- [Installation de WordPress sous Linux](https://www.it-connect.fr/installation-de-wordpress-sous-linux/).
- [Installer un serveur LAMP (Linux, Apache, MariaDB, PHP) sous Debian](https://www.it-connect.fr/installer-un-serveur-lamp-linux-apache-mariadb-php-sous-debian-11/).

Ces guides m’ont servi de base pour préparer les services et installer le CMS. Bien que l’URL du guide LAMP conserve la mention Debian 11, l’article consulté est désormais consacré à Debian 13. La capture de mon installation montre ici PHP 8.4.

WordPress utilise PHP et une base de données MariaDB. La capture suivante montre que plusieurs extensions PHP 8.4 sont déjà installées, notamment `mysql`, `curl`, `gd` et `zip`. Elles permettent respectivement de communiquer avec la base de données, de réaliser des requêtes HTTP, de traiter des images et de manipuler des archives.

![3.1. Environnement PHP](../../assets/situations/bloc2-services/web-02-3-1-environnement-php.png)

*Figure 1 — Vérification des extensions PHP sur web0.*

Le paquet `mcrypt` apparaît également dans la commande de la capture ; sa présence ne constitue pas un prérequis général à l’installation de WordPress. Le message « impossible de résoudre l’hôte web0 » concerne la résolution du nom local du serveur et n’empêche pas ici la vérification des paquets. La cohérence du nom `web0` avec `/etc/hostname` et `/etc/hosts` est à contrôler en cas de réapparition de ce message.

### 3.2. Installation depuis le navigateur

Les fichiers WordPress sont placés dans `/var/www/html`. L’accès initial à `http://192.36.3.20` permet d’ouvrir l’assistant d’installation, dont la première étape consiste à choisir la langue.

![3.2. Installation depuis le navigateur](../../assets/situations/bloc2-services/web-03-3-2-installation-depuis-le-navigateur.png)

*Figure 2 — Ouverture de l’assistant WordPress depuis l’adresse IP du serveur.*

L’installation se poursuit avec les paramètres de connexion à la base de données et la création du compte d’administration. Les identifiants de base de données ne sont pas reproduits dans cette documentation.

Après l’installation, l’accès au tableau de bord confirme que WordPress est opérationnel et que les pages PHP sont correctement exécutées.

![3.2. Installation depuis le navigateur](../../assets/situations/bloc2-services/web-04-3-2-installation-depuis-le-navigateur.png)

*Figure 3 — Tableau de bord WordPress accessible sur web0.*

Cette capture valide l’installation du CMS. Elle ne présente pas encore un site vitrine personnalisé avec le contenu de l’agence.

## 4. Configuration des deux VirtualHosts

### 4.1. VirtualHost WordPress

Le site WordPress utilise le fichier `/etc/apache2/sites-available/000-default.conf`. J’y renseigne le nom `www0.californie.cub.sioplc.fr` tout en conservant sa racine `/var/www/html`.

La configuration utile est la suivante :

```apache
<VirtualHost *:80>
    ServerName www0.californie.cub.sioplc.fr
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    <Directory /var/www/html/scanner>
        AllowOverride None
        Require all denied
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

![4.1. VirtualHost WordPress](../../assets/situations/bloc2-services/web-05-4-1-virtualhost-wordpress.png)

*Figure 4 — VirtualHost WordPress et interdiction d’accès au dossier scanner depuis ce site.*

Le scanner étant situé dans un sous-répertoire de la racine WordPress, le bloc `Directory` interdit son accès via `http://www0.californie.cub.sioplc.fr/scanner/`. Cela évite de proposer un autre chemin d’accès qui contournerait les restrictions définies dans le VirtualHost scanner. Cette interdiction s’applique ici dans le contexte du site WordPress.

### 4.2. Déploiement des fichiers du scanner

L’application provient du dépôt [command-attack](https://github.com/kferrandonFulbert/command-attack). Il s’agit d’une interface PHP permettant de lancer un ping vers une machine du réseau, sans base de données propre à cette application.

Les commandes utilisées pour récupérer et déposer les fichiers sont :

```bash
cd /tmp
git clone https://github.com/kferrandonFulbert/command-attack.git
sudo mkdir -p /var/www/html/scanner
git -C command-attack archive HEAD | sudo tar -x -C /var/www/html/scanner
```

L’export avec `git archive` copie les fichiers suivis par le dépôt sans publier le répertoire interne `.git` dans la racine web.

### 4.3. Premier VirtualHost scanner : restriction au VLAN Admin

Je crée `/etc/apache2/sites-available/scanner0.conf`. Dans un premier temps, le site est limité aux adresses du VLAN Admin :

```apache
<VirtualHost *:80>
    ServerName scanner0.californie.cub.sioplc.fr
    DocumentRoot /var/www/html/scanner

    <Directory /var/www/html/scanner>
        Options -Indexes
        AllowOverride None
        DirectoryIndex index.php
        Require ip 192.168.3.192/28
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/scanner0-error.log
    CustomLog ${APACHE_LOG_DIR}/scanner0-access.log combined
</VirtualHost>
```

![4.3. Premier VirtualHost scanner : restriction au VLAN Admin](../../assets/situations/bloc2-services/web-06-4-3-premier-virtualhost-scanner-restriction-au-vlan-admin.png)

*Figure 5 — Configuration initiale du scanner avec restriction par adresse IP, avant ajout de l’authentification.*

`Options -Indexes` empêche l’affichage automatique du contenu d’un répertoire sans page d’index. `AllowOverride None` empêche un fichier `.htaccess` du scanner de modifier les règles définies dans cette configuration. `DirectoryIndex index.php` définit sa page d’accueil. Les journaux propres au site facilitent le diagnostic des accès et des erreurs.

### 4.4. Activation et vérification

Après l’enregistrement des fichiers, j’active le site et vérifie la syntaxe :

```bash
sudo a2ensite scanner0.conf
sudo apache2ctl configtest
```

Lorsque le contrôle retourne `Syntax OK`, je recharge Apache puis j’affiche les VirtualHosts :

```bash
sudo systemctl reload apache2
sudo apache2ctl -S
```

Le résultat présente deux VirtualHosts sur le port 80 : `www0.californie.cub.sioplc.fr` et `scanner0.californie.cub.sioplc.fr`. WordPress reste le site par défaut, notamment pour une requête effectuée directement vers l’adresse IP sans nom de site correspondant.

## 5. Enregistrements DNS et accès par nom

La zone DNS de l’agence associe les noms des sites au serveur web. La configuration retenue utilise un enregistrement A pour le serveur et deux alias CNAME :

```dns
web0       IN A      192.36.3.20
www0       IN CNAME  web0.californie.cub.sioplc.fr.
scanner0   IN CNAME  web0.californie.cub.sioplc.fr.
```

Ainsi, un changement d’adresse du serveur ne nécessite de modifier que l’enregistrement A de `web0`. Le point final des cibles CNAME indique un nom pleinement qualifié. Les enregistrements A de `ns0` et `ns1` sont conservés pour les serveurs DNS.

Après modification de la zone, le numéro de série SOA doit être augmenté et la zone rechargée. Le fichier de zone utilisé est `/var/cache/bind/db.californie.cub.sioplc.fr`.

```bash
sudo named-checkzone californie.cub.sioplc.fr /var/cache/bind/db.californie.cub.sioplc.fr
sudo rndc reload californie.cub.sioplc.fr
```

Le rechargement s’effectue après un contrôle de zone réussi. Depuis un poste client, la résolution est vérifiée avec :

```bash
dig A scanner0.californie.cub.sioplc.fr
```

![5. Enregistrements DNS et accès par nom](../../assets/situations/bloc2-services/web-07-5-enregistrements-dns-et-acces-par-nom.png)

*Figure 6 — VirtualHosts actifs, résultat de résolution vers 192.36.3.20 et zone DNS configurée avec deux CNAME.*

La réponse `dig` visible présente un statut `NOERROR` et l’adresse attendue `192.36.3.20`. Elle est antérieure à la capture du fichier configuré en CNAME et affiche encore une réponse A directe : elle valide la résolution vers la bonne IP, mais ne constitue pas à elle seule une vérification du rechargement des nouveaux alias.

L’ouverture de `http://scanner0.californie.cub.sioplc.fr` permet ensuite d’afficher le formulaire de diagnostic.

![5. Enregistrements DNS et accès par nom](../../assets/situations/bloc2-services/web-08-5-enregistrements-dns-et-acces-par-nom.png)

*Figure 7 — Interface du scanner accessible par son nom DNS, avant la mise en place de l’authentification.*

Le nom demandé reste `scanner0.californie.cub.sioplc.fr` dans la requête HTTP, même lorsque sa résolution passe par un CNAME. Apache sélectionne donc le bon VirtualHost.

## 6. Authentification et filtrage du scanner

### 6.1. Création du compte Apache

L’authentification repose sur un fichier de mots de passe distinct des comptes WordPress. Le compte `etudiant` est créé avec l’outil `htpasswd` :

```bash
sudo apt install apache2-utils
sudo htpasswd -c /etc/apache2/scanner0.htpasswd etudiant
sudo chown root:www-data /etc/apache2/scanner0.htpasswd
sudo chmod 640 /etc/apache2/scanner0.htpasswd
```

Le mot de passe est saisi à l’invite et n’est pas inscrit dans le VirtualHost. Le fichier est placé hors de la racine web ; il contient une empreinte du mot de passe. L’option `-c` est réservée à sa création initiale, car elle écraserait un fichier existant.

Les modules nécessaires peuvent être activés avec :

```bash
sudo a2enmod auth_basic authn_file authz_user authz_host
```

### 6.2. Configuration finale du scanner

La restriction IP est complétée par l’authentification Basic dans le même bloc `Directory` :

```apache
<VirtualHost *:80>
    ServerName scanner0.californie.cub.sioplc.fr
    DocumentRoot /var/www/html/scanner

    <Directory /var/www/html/scanner>
        Options -Indexes
        AllowOverride None
        DirectoryIndex index.php

        AuthType Basic
        AuthName "Scanner Californie - Acces administrateurs"
        AuthBasicProvider file
        AuthUserFile /etc/apache2/scanner0.htpasswd

        <RequireAll>
            Require ip 192.168.3.192/28
            Require valid-user
        </RequireAll>
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/scanner0-error.log
    CustomLog ${APACHE_LOG_DIR}/scanner0-access.log combined
</VirtualHost>
```

![6.2. Configuration finale du scanner](../../assets/situations/bloc2-services/web-09-6-2-configuration-finale-du-scanner.png)

*Figure 8 — Configuration finale combinant le réseau Admin et l’authentification Apache.*

`AuthType Basic` active l’authentification, `AuthBasicProvider file` utilise un fichier local et `AuthUserFile` précise son emplacement. `Require valid-user` exige un compte valide. Le conteneur `RequireAll` impose le cumul des conditions : un compte valide ne suffit pas si le poste est situé hors du VLAN Admin.

Après cette modification, je contrôle à nouveau la syntaxe et recharge Apache :

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

La seconde commande ne doit être exécutée que si le contrôle de syntaxe réussit.

### 6.3. Test depuis le VLAN Admin

Depuis le VLAN Admin, le navigateur demande un identifiant et un mot de passe avant de donner accès au scanner.

![6.3. Test depuis le VLAN Admin](../../assets/situations/bloc2-services/web-10-6-3-test-depuis-le-vlan-admin.png)

*Figure 9 — Demande d’authentification HTTP Basic avec le compte etudiant.*

L’accès après saisie des bons identifiants a été confirmé lors du test. La capture montre la demande d’authentification elle-même. Le navigateur signale également que la connexion n’est pas privée : le site fonctionne en HTTP, sans chiffrement TLS.

### 6.4. Test depuis le VLAN client

Pour vérifier le filtrage, le poste de test utilise ensuite les paramètres du VLAN client :

| Paramètre | Valeur observée |
|---|---|
| Adresse IPv4 | `192.168.3.130` |
| Masque | `255.255.255.192` (`/26`) |
| Réseau correspondant | `192.168.3.128/26` |
| Passerelle | `192.168.3.190` |
| Serveurs DNS | `192.168.3.10` et `192.168.3.11` |

![6.4. Test depuis le VLAN client](../../assets/situations/bloc2-services/web-11-6-4-test-depuis-le-vlan-client.png)

*Figure 10 — Configuration du poste client hors du réseau Admin autorisé.*

L’accès au même nom de domaine affiche une page **Forbidden** :

![6.4. Test depuis le VLAN client](../../assets/situations/bloc2-services/web-12-6-4-test-depuis-le-vlan-client.png)

*Figure 11 — Refus d’accès HTTP 403 depuis le VLAN client.*

Ce résultat montre que la requête atteint Apache, mais que le serveur refuse l’accès à la ressource. Il ne s’agit donc pas d’un simple délai d’attente réseau. Le comportement observé correspond à la restriction du scanner au VLAN Admin.

## 7. Fiche recette

Les tests suivants récapitulent les résultats observés et les éléments restant à vérifier. Une configuration présente dans un fichier n’est pas assimilée à un test d’accès réalisé.

| Réf. | Vérification                                                       | Résultat attendu                           | Résultat observé / preuve                                                  | État                         |
| ---- | ------------------------------------------------------------------ | ------------------------------------------ | -------------------------------------------------------------------------- | ---------------------------- |
| T01  | Accès à l’administration WordPress                                 | Tableau de bord accessible après connexion | Tableau de bord visible, figure 3                                          | Validé                       |
| T02  | Présence des deux VirtualHosts                                     | Deux noms distincts sur le port 80         | Sortie `apache2ctl -S`, figure 6                                           | Validé                       |
| T03  | Résolution de scanner0                                             | Adresse `192.36.3.20`                      | Réponse `dig` avec `NOERROR`, figure 6                                     | Validé pour la résolution IP |
| T04  | Affichage du site scanner par son nom                              | Formulaire PHP affiché                     | Formulaire visible, figure 7                                               | Validé                       |
| T05  | Demande d’authentification depuis le VLAN Admin                    | Invite de connexion avant accès            | Fenêtre d’authentification, figure 9                                       | Validé                       |
| T06  | Accès depuis le VLAN Admin avec le bon compte                      | Accès autorisé                             | Résultat confirmé lors de la manipulation                                  | Validé                       |
| T07  | Accès depuis le VLAN client                                        | Refus par Apache                           | Poste `192.168.3.130/26` et page Forbidden, figures 10 et 11               | Validé                       |

Les résultats valident l’hébergement des deux sites et les principaux contrôles d’accès au scanner.
## 8. Aller plus loin

### 8.1. Localisation et correction de la faille de l’application de scan

La faille se situe dans le fichier **`/var/www/html/scanner/index.php`**, dans l’appel à `exec()` qui construit la commande ping. Dans la version du dépôt examinée, il s’agit de la ligne 54 :

```php
exec("ping " . $_GET['ip'], $reponse, $retour);
```

La valeur du paramètre HTTP `ip`, issue du formulaire et contrôlée par l’utilisateur, est directement concaténée à une commande système. Cette construction expose l’application à une **injection de commandes** : une saisie détournée peut être interprétée par le shell au lieu de rester une simple adresse à tester.

Les commandes s’exécuteraient avec les droits du processus PHP, généralement ceux de `www-data` dans cette installation, et non automatiquement avec les droits root. Le filtrage IP et le mot de passe limitent les personnes pouvant atteindre cette page, mais ne suppriment pas la vulnérabilité du code.

#### Correction du fonctionnement et de l’injection de commandes

Le dépannage réalisé le 12 novembre 2026 a porté sur deux points distincts : l’exécution du ping et l’affichage de son résultat. Sous Linux avec iputils, l’option `-c 4` limite le nombre de requêtes et `-w 6` fixe une durée totale maximale de six secondes. Sans limite, le ping peut continuer à s’exécuter alors que le script attend sa fin avant d’afficher les lignes. Un espace doit séparer `6` de l’adresse IP pour que les arguments ne soient pas collés. Source : [manuel de ping](https://man7.org/linux/man-pages/man8/ping.8.html)

L’ajout temporaire de `var_dump($retour, $reponse)` a permis de constater un code de retour `0` et quatre réponses de `192.168.3.10`. L’exécution de la commande fonctionnait donc à ce stade. La ligne d’affichage utilisant `mb_convert_encoding()` a ensuite été remplacée par `htmlspecialchars()`. Cette modification évite l’appel à la conversion et échappe les caractères spéciaux HTML avant affichage ; elle ne prouve pas, à elle seule, que l’extension `mbstring` était absente. Source : [documentation de htmlspecialchars()](https://www.php.net/manual/fr/function.htmlspecialchars.php).

Pour corriger également l’injection, le bloc PHP de `/var/www/html/scanner/index.php` peut être remplacé par le suivant, sans modifier le formulaire ni la structure HTML :

```php
<?php
if (isset($_GET['ip'])) {
    $ip = $_GET['ip'];

    // Refuser une valeur non textuelle ou une adresse IPv4 invalide.
    if (!is_string($ip)
        || filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4) === false) {
        echo 'Adresse IPv4 invalide.';
    } else {
        $reponse = [];
        $retour = 0;

        // Linux/iputils : quatre requêtes, six secondes au maximum.
        exec(
            "ping -n -c 4 -w 6 " . escapeshellarg($ip) . " 2>&1",
            $reponse,
            $retour
        );

        foreach ($reponse as $ligne) {
            echo htmlspecialchars(
                $ligne,
                ENT_QUOTES | ENT_SUBSTITUTE,
                'UTF-8'
            ) . '<br>';
        }

        if ($retour !== 0) {
            echo 'Le ping a échoué ou n’a pas obtenu les réponses attendues. '
                . 'Code de retour : ' . (int) $retour . '<br>';
        }
    }
}
?>
```

La correction conserve l’appel à `exec()` et la boucle d’affichage. Les protections ont des rôles différents :

- `is_string()` écarte les paramètres reçus sous forme de tableau et `FILTER_VALIDATE_IP` avec `FILTER_FLAG_IPV4` n’accepte qu’une adresse IPv4 valide. Une saisie contenant une commande ajoutée est refusée avant l’appel à `exec()`. Source : [filtres de validation PHP](https://www.php.net/manual/fr/filter.constants.validation.php).
- `escapeshellarg($ip)` transmet l’adresse comme un seul argument du shell, au lieu de l’insérer directement dans la commande. La validation et l’échappement sont complémentaires. Source : [documentation de escapeshellarg()](https://www.php.net/manual/fr/function.escapeshellarg.php).
- `2>&1` récupère aussi les erreurs de la commande dans `$reponse`. `$retour` permet d’en afficher le code de sortie en cas d’échec. Les lignes temporaires de diagnostic `var_dump()` ne sont pas conservées. Source : [documentation de exec()](https://www.php.net/manual/fr/function.exec.php).
- `htmlspecialchars()` protège l’affichage HTML ; ce n’est pas cette fonction qui corrige l’injection de commandes. Source : [documentation de htmlspecialchars()](https://www.php.net/manual/fr/function.htmlspecialchars.php).

La validation du format d’une IP ne limite pas les destinations aux réseaux de l’entreprise. Une liste de destinations ou de sous-réseaux autorisés reste une amélioration à prévoir. Les restrictions Apache du VLAN Admin et l’authentification doivent être conservées.

#### Vérification du correctif

La capture du navigateur fournie le 12 novembre 2026 montre désormais un résultat lisible pour `192.168.3.196` :

![Vérification du correctif](../../assets/situations/bloc2-services/web-13-verification-du-correctif.png)

```text
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 2.289/2.379/2.446/0.060 ms
```

### 8.2. Renforcement de la sécurité d’Apache

Les mesures suivantes sont des pistes d’amélioration, distinctes des réglages déjà réalisés :

- Mettre en place **HTTPS** pour chiffrer les échanges, en particulier les identifiants transmis par l’authentification Basic.
- Maintenir Debian, Apache et PHP à jour et désactiver les modules inutilisés.
- Limiter les droits du service web : lecture des fichiers nécessaires et écriture uniquement dans les répertoires qui en ont besoin.
- Conserver l’interdiction de l’indexation des répertoires et protéger les fichiers sensibles contre un téléchargement direct.
- Réduire les informations affichées dans les réponses d’erreur, notamment avec `ServerTokens Prod` et `ServerSignature Off`. La figure 11 expose actuellement la version d’Apache et le système Debian.
- Surveiller les journaux d’accès et d’erreurs pour repérer les refus répétés ou des requêtes inhabituelles.
- Renforcer l’isolation entre les applications, par exemple avec des utilisateurs et des pools PHP-FPM distincts. Deux VirtualHosts ne constituent pas une isolation des processus : un scanner compromis pourrait affecter WordPress si les droits le permettent.

![8.2. Renforcement de la sécurité d’Apache](../../assets/situations/bloc2-services/web-14-8-2-renforcement-de-la-securite-dapache.png)

![8.2. Renforcement de la sécurité d’Apache](../../assets/situations/bloc2-services/web-15-8-2-renforcement-de-la-securite-dapache.png)

Source : [Conseils de sécurité Apache](https://httpd.apache.org/docs/2.4/misc/security_tips.html) et [Xavier Web Design](https://xavierwebdesign.fr/securiser-serveur-apache-headers-securite-http/)
### 8.3. Renforcement de la sécurité de WordPress

Pour WordPress, les principales améliorations sont les suivantes :

- Mettre régulièrement à jour le cœur, les thèmes et les extensions ; supprimer les composants inutilisés et privilégier des sources fiables.
- Utiliser des mots de passe robustes, des comptes nominatifs et une authentification multifacteur adaptée. Réserver le rôle administrateur aux tâches qui l’exigent.
- Activer HTTPS pour protéger les connexions et les sessions d’administration.
- Protéger `wp-config.php` et utiliser un compte de base de données dédié, limité aux besoins de WordPress.
- Limiter les permissions d’écriture et désactiver l’éditeur de fichiers intégré au tableau de bord avec `DISALLOW_FILE_EDIT` lorsque son usage n’est pas nécessaire.
- Sauvegarder les fichiers et la base de données, conserver une copie séparée du serveur et tester la restauration.
- Surveiller les connexions et les modifications inhabituelles, puis limiter les tentatives de connexion abusives.

Source : [Guide officiel de renforcement de WordPress](https://developer.wordpress.org/advanced-administration/security/hardening/).

## 9. Bilan

Le serveur web0 héberge WordPress et le scanner sur la même adresse IP, avec deux noms de domaine et deux VirtualHosts Apache. L’accès au scanner est soumis à l’appartenance au VLAN Admin et à une authentification Apache. Le test depuis le VLAN client retourne un refus Forbidden, tandis que l’accès depuis le VLAN Admin avec les bons identifiants fonctionne.

L’installation reste un environnement pédagogique en HTTP. La vulnérabilité d’injection de commandes du scanner est identifiée et un correctif associant validation IPv4 et échappement de l’argument est documenté en section 8.1. Le fonctionnement du ping et de son affichage a été constaté le 12 novembre 2026 ; le déploiement du bloc complet et les tests de refus des entrées invalides restent à confirmer. Les mesures de durcissement proposées constituent des améliorations à mettre en œuvre ultérieurement, et les contrôles non documentés figurent explicitement dans la fiche recette.

## 10. Ressources

- [IT-Connect : installation de WordPress sous Linux](https://www.it-connect.fr/installation-de-wordpress-sous-linux/).
- [IT-Connect : installation d’un serveur LAMP sous Debian](https://www.it-connect.fr/installer-un-serveur-lamp-linux-apache-mariadb-php-sous-debian-11/).
- Sujet : *Activité 2 – Mise en place d’un service Web au sein d’une agence de l’entreprise CUB*, Quentin Demoulière, Lycée PLC.
- [Dépôt de l’application command-attack](https://github.com/kferrandonFulbert/command-attack).
- [Apache : conteneur RequireAll](https://httpd.apache.org/docs/2.4/mod/mod_authz_core.html#requireall).
- [Apache : contrôle d’accès par adresse IP](https://httpd.apache.org/docs/2.4/mod/mod_authz_host.html#requireip).
- [Apache : conseils de sécurité](https://httpd.apache.org/docs/2.4/misc/security_tips.html).
- [WordPress : renforcement de la sécurité](https://developer.wordpress.org/advanced-administration/security/hardening/).
