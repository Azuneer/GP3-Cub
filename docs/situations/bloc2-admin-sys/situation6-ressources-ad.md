# Situation 6 : Création des ressources dans Active Directory

> :bust_in_silhouette: **Fiche rédigée par** : GADONNAUD Ewen  
> :mortar_board: **Formation** : BTS SIO 2ème année — option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Décembre 2026

![Logo CUB](../../assets/logo_cub.png){ width="150" }

---
## Contexte et objectif

Dans le contexte CUB, nous administrons le domaine **local.californie.cub.sioplc.fr** et son contrôleur **ServeurAD0** depuis ServeurWAC. Nous organisons l'annuaire, créons les comptes et les groupes, intégrons un poste et préparons les partages en appliquant la méthode AGDLP. Le sujet et son organigramme constituent la référence de cette fiche.

## Partie 1 — Organiser les ressources de l'agence

### Questions 1 à 3 — Unités d'organisation

Nous créons les UO `Direction`, `Informatique` et `Salles` à la racine du domaine, puis `Infrasys` dans `Informatique` et `S01` dans `Salles`. Les UO sont protégées contre la suppression accidentelle. Leur nom commence par une majuscule et ne comporte pas d'accent.

Les UO regroupent les objets selon leur fonction ; elles facilitent la délégation d'administration et l'application ciblée de stratégies de groupe. Elles ne remplacent pas les groupes de sécurité utilisés pour accorder des droits.

![Questions 1 à 3 — Unités d'organisation](../../assets/situations/bloc2-admin-sys/ad-ressources-02-questions-1-a-3-unites-d-organisation.png)

## Partie 2 — Créer les comptes et groupes

### Questions 4 à 7 — Utilisateurs et groupes globaux

Nous créons les groupes de sécurité globaux `G_Direction`, `G_Informatique` et `G_Infrasys` dans leurs UO. Nous utilisons les identités de l'organigramme avec la convention **première lettre du prénom suivie du nom**, sans accent, par exemple `gkirk` et `lfranchi`. Le mot de passe initial est temporaire et son changement est imposé à la première connexion.

Nous ajoutons les utilisateurs au groupe global de leur service. Le groupe `G_Infrasys` est membre de `G_Informatique` : ses utilisateurs appartiennent ainsi indirectement au groupe informatique.

![Questions 4 à 7 — Utilisateurs et groupes globaux](../../assets/situations/bloc2-admin-sys/ad-ressources-03-questions-4-a-7-utilisateurs-et-groupes-globaux.png)

![Questions 4 à 7 — Utilisateurs et groupes globaux](../../assets/situations/bloc2-admin-sys/ad-ressources-04-questions-4-a-7-utilisateurs-et-groupes-globaux.png)

![Questions 4 à 7 — Utilisateurs et groupes globaux](../../assets/situations/bloc2-admin-sys/ad-ressources-05-questions-4-a-7-utilisateurs-et-groupes-globaux.png)

## Partie 3 — Préparer la méthode AGDLP

### Questions 8 à 11 — Groupes locaux et permissions

Nous créons `DL_Informatique_ro` et `DL_Informatique_rw` comme groupes de sécurité de domaine local. Nous ajoutons `G_Informatique` au groupe de lecture `DL_Informatique_ro`. L'appartenance au groupe d'écriture dépend des besoins précisés pour la ressource concernée.

La méthode **AGDLP** suit le chemin : compte (**A**) → groupe global de métier (**G**) → groupe de domaine local associé à la ressource (**DL**) → permission (**P**). Par exemple :

`lfranchi → G_Infrasys → G_Informatique → DL_Informatique_ro → lecture sur la ressource concernée`.

L'attribution aux groupes locaux évite de modifier les listes de permissions pour chaque arrivée ou départ : nous ajustons les appartenances aux groupes. Les permissions ne prennent effet sur une ressource qu'après leur attribution sur celle-ci.

![Questions 8 à 11 — Groupes locaux et permissions](../../assets/situations/bloc2-admin-sys/ad-ressources-06-questions-8-a-11-groupes-locaux-et-permissions.png)

## Partie 4 — Intégrer et classer un poste client

### Questions 12 à 14 — Jonction et classement

Nous vérifions la résolution DNS du domaine depuis le poste Windows, puis nous le joignons au domaine avec un compte autorisé. Après redémarrage, nous testons la connexion d'un utilisateur du domaine et déplaçons l'objet ordinateur dans `Salles / S01` depuis RSAT. Nous vérifions ensuite son emplacement.

![Questions 12 à 14 — Jonction et classement](../../assets/situations/bloc2-admin-sys/ad-ressources-07-questions-12-a-14-jonction-et-classement.png)

![Questions 12 à 14 — Jonction et classement](../../assets/situations/bloc2-admin-sys/ad-ressources-08-questions-12-a-14-jonction-et-classement.png)

![Questions 12 à 14 — Jonction et classement](../../assets/situations/bloc2-admin-sys/ad-ressources-09-questions-12-a-14-jonction-et-classement.png)

## Partie 5 — Application des permissions

### Questions 15 et 16 — Volume et partage personnel

Nous ajoutons à ServeurAD0 un disque virtuel SCSI de **5 Go**, puis nous initialisons et formatons un volume NTFS `DATA`, associé à la lettre `F:`. Nous séparons ainsi les données des utilisateurs des fichiers du système.

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-10-questions-15-et-16-volume-et-partage-personnel.png)

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-11-questions-15-et-16-volume-et-partage-personnel.png)

Nous créons `F:\PersoUtilisateurs` et son partage SMB. Le sujet prévoit le partage masqué `PersoUtilisateurs$`, avec contrôle total pour les administrateurs du domaine et lecture pour Tout le monde au départ. La liste de partages relevée ensuite affiche `PersoUtilisateurs` sans `$` : nous devons confirmer ou corriger ce nom si le partage masqué est exigé.

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-12-questions-15-et-16-volume-et-partage-personnel.png)

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-13-questions-15-et-16-volume-et-partage-personnel.png)

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-14-questions-15-et-16-volume-et-partage-personnel.png)

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-15-questions-15-et-16-volume-et-partage-personnel.png)

![Questions 15 et 16 — Volume et partage personnel](../../assets/situations/bloc2-admin-sys/ad-ressources-16-questions-15-et-16-volume-et-partage-personnel.png)

### Questions 17 à 21 — Dossier personnel et droits effectifs

Dans les propriétés du compte `jguy`, nous configurons un lecteur personnel `P:` avec un chemin de la forme `\\SERVEURAD0\PersoUtilisateurs$\%USERNAME%`, à adapter au nom effectif du partage. Nous contrôlons la création du répertoire et son accès depuis un poste client.

![Questions 17 à 21 — Dossier personnel et droits effectifs](../../assets/situations/bloc2-admin-sys/ad-ressources-17-questions-17-a-21-dossier-personnel-et-droits-effectifs.png)

Au premier essai, Juliana ne peut pas créer de répertoire dans son dossier personnel : nous examinons les permissions de partage et les autorisations NTFS. Nous modifions le droit de partage demandé par l'exercice et vérifions les autorisations NTFS du dossier personnel avant de refaire l'essai.

![Questions 17 à 21 — Dossier personnel et droits effectifs](../../assets/situations/bloc2-admin-sys/ad-ressources-18-questions-17-a-21-dossier-personnel-et-droits-effectifs.png)

![Questions 17 à 21 — Dossier personnel et droits effectifs](../../assets/situations/bloc2-admin-sys/ad-ressources-19-questions-17-a-21-dossier-personnel-et-droits-effectifs.png)

Les deux niveaux interviennent lors d'un accès réseau : le partage SMB et NTFS doivent autoriser l'opération. Un droit de modification sur le partage ne suffit donc pas si NTFS autorise seulement la lecture, et inversement.

### Question 22 — Finaliser le peuplement de l'annuaire

Nous complétons l'arborescence à partir de l'organigramme : `Direction`, `Clients`, `Comptabilite`, `Informatique` et `Salles`, avec `Infrasys` et `Dev` sous `Informatique` et `S01`, `S02`, `S03` sous `Salles`.

| Service | Comptes |
|---|---|
| Direction | `jguy`, `gkirk` |
| Clients | `dvance`, `lblanche`, `ldupont`, `dboisson` |
| Comptabilité | `jfavier` |
| Infrasys | `lfranchi`, `mgiorgi`, `ahilmi` |
| Dev | `aleca`, `lflorent`, `jflori` |

Nous utilisons les groupes globaux de service et préparons les groupes locaux de domaine pour les ressources. Le peuplement a été réalisé au moyen d'un script PowerShell ; les comptes déjà existants ont été conservés.

### Question 23 — Créer les dossiers partagés

Nous créons les dossiers et partages suivants sur `ServeurAD0`. Le partage personnel existait déjà.

| Dossier local | Partage SMB |
|---|---|
| `F:\Direction\Travail` | `Direction-Travail` |
| `F:\Direction\Ressources` | `Direction-Ressources` |
| `F:\Direction\Depot` | `Direction-Depot` |
| `F:\Info\Infrasys\Travail` | `Infrasys-Travail` |
| `F:\Info\Infrasys\Ressources` | `Infrasys-Ressources` |

Nous vérifions les partages avec `Get-SmbShare | Select-Object Name, Path`.

### Question 24 — Matrice des permissions AGDLP

| Dossier | Groupe global / utilisateur | Groupe local de domaine | Permission NTFS retenue |
|---|---|---|---|
| Direction / Travail | `G_Direction` | `DL_Dir_Travail` | Lecture et écriture sans suppression générale ; `Créateur propriétaire` peut modifier et supprimer ses propres nouveaux éléments. |
| Direction / Ressources | `G_Direction` | `DL_Dir_Ressources_ro` | Lecture et exécution. |
| Direction / Ressources | `jguy` → `G_Dir_Responsable` | `DL_Dir_Ressources_rw` | Modification. |
| Direction / Depot | `G_Direction` | `DL_Dir_Depot` | Dépôt sans suppression ; liste du dossier autorisée à sa racine pour permettre son ouverture. |
| Direction / Depot | `jguy` → `G_Dir_Responsable` | `DL_Dir_Depot_rw` | Modification. |
| Infrasys / Travail | `G_Infrasys` | `DL_Infra_Travail_rw` | Modification. |
| Infrasys / Ressources | `G_Infrasys` | `DL_Infra_Ressources_ro` | Lecture et exécution. |
| Infrasys / Ressources | `lfranchi` → `G_Infrasys_Responsable` | `DL_Infra_Ressources_rw` | Modification. |

Les permissions de partage autorisent les groupes concernés et le contrôle total aux administrateurs du domaine. Les permissions NTFS affinent ensuite les opérations. Sur `Direction / Depot`, nous avons ajouté le droit de lister le dossier après un premier refus d'ouverture pour Gaëlle ; elle a ensuite pu déposer un fichier sans le supprimer. Ce droit de liste à la racine n'accorde pas automatiquement la lecture du contenu des fichiers.

### Question 25 — Recette

Nous avons testé les accès après reconnexion des utilisateurs afin de prendre en compte leurs nouvelles appartenances. Les résultats ci-dessous reprennent les essais confirmés ; les captures illustrent les états visibles, mais n'identifient pas toutes le compte connecté ni chaque opération.

| Test | Résultat communiqué / preuve |
|---|---|
| Direction / Travail : lecture, modification, suppression limitée au créateur | Essais confirmés comme fonctionnels. |
| Direction / Ressources : Direction en lecture, Juliana en modification | Essais confirmés comme fonctionnels. |
| Direction / Depot : Gaëlle dépose sans supprimer | Essai confirmé après ajout du droit de lister le dossier. |
| Direction / Depot : Juliana crée, modifie et supprime | Essai confirmé ; la capture montre le fichier `test-julian` dans le partage. |
| Infrasys / Travail : Luc crée, modifie et supprime | Essai confirmé ; captures du fichier ouvert puis du dossier vide. |
| Infrasys / Ressources : Luc crée, modifie et supprime | Essai confirmé ; captures du fichier ouvert puis du dossier vide. |
| Infrasys / Ressources : Michel ne peut pas créer ou modifier | Essai confirmé ; capture d'un refus d'autorisation sur le dossier. |

**Direction — dépôt :**

![Question 25 — Recette](../../assets/situations/bloc2-admin-sys/ad-ressources-20-question-25-recette.png)

**Infrasys — travail : fichier de test puis dossier vide après l'essai de suppression.**

![Question 25 — Recette](../../assets/situations/bloc2-admin-sys/ad-ressources-21-question-25-recette.png)

![Question 25 — Recette](../../assets/situations/bloc2-admin-sys/ad-ressources-22-question-25-recette.png)

**Infrasys — ressources : fichier de test puis dossier vide après l'essai de suppression.**

![Question 25 — Recette](../../assets/situations/bloc2-admin-sys/ad-ressources-23-question-25-recette.png)

![Question 25 — Recette](../../assets/situations/bloc2-admin-sys/ad-ressources-24-question-25-recette.png)

**Infrasys — ressources : refus lors de l'essai avec Michel.**

![Question 25 — Recette](../../assets/situations/bloc2-admin-sys/ad-ressources-25-question-25-recette.png)

Les essais de droits ont été confirmés comme fonctionnels. Pour la livraison, nous conservons la réserve sur le nom exact du partage personnel masqué et distinguons les observations directement visibles des résultats déclarés.

## Réponses aux questions ouvertes

### Question 3 — Pourquoi utiliser des UO ?

Nous utilisons les unités d'organisation pour classer les utilisateurs, groupes et ordinateurs selon la structure de l'agence. Nous pouvons déléguer l'administration d'une UO et y lier des stratégies de groupe adaptées, par exemple pour configurer les postes d'une salle. La protection contre la suppression accidentelle réduit le risque de suppression involontaire. Les UO ne donnent pas, à elles seules, des droits d'accès aux fichiers.

### Question 10 — Exemple AGDLP

Pour Luc Franchi, nous obtenons le chemin suivant pour une ressource informatique en lecture :

**A** `lfranchi` → **G** `G_Infrasys` → **G** `G_Informatique` → **DL** `DL_Informatique_ro` → **P** lecture sur la ressource à laquelle cette permission est attribuée.

L'imbrication d'un groupe global dans un autre reflète le rattachement d'Infrasys au service informatique. Pour `Infrasys-Ressources`, nous utilisons les groupes locaux propres à ce dossier, comme indiqué dans la matrice.

### Question 11 — Pourquoi attribuer les droits à un groupe local de domaine ?

Nous attribuons les permissions au groupe local lié à la ressource plutôt qu'à chaque personne. Lorsqu'une personne rejoint ou quitte un service, nous modifions son appartenance au groupe global : nous évitons de reprendre les permissions de tous les dossiers. Cette organisation rend les droits plus lisibles et facilite leur contrôle. L'accès effectif dépend toujours de toutes les appartenances et permissions applicables.

### Question 15 — Pourquoi séparer les données du système ?

Nous plaçons les données sur le volume `DATA`, distinct du volume système, pour faciliter leur gestion, le suivi de l'espace et leur sauvegarde. Une réinstallation du système peut ainsi être organisée sans placer les données utilisateurs dans le même volume. Cette séparation ne remplace pas une sauvegarde indépendante : un incident touchant le stockage peut affecter les deux volumes.

### Questions 18 et 19 — Pourquoi la création échoue-t-elle dans le dossier personnel ?

Dans le scénario initial, nous configurons le partage pour donner **Lecture** à Tout le monde. Même si les permissions NTFS du dossier personnel donnent à Juliana des droits plus étendus, l'accès par le réseau reste limité par les permissions du partage : la création échoue donc si le partage ne permet que la lecture. Il faut vérifier les autorisations réellement affichées aux deux niveaux avant d'attribuer précisément la cause à l'un d'eux.

### Questions 20 et 21 — Pourquoi les deux niveaux interviennent-ils ?

Nous donnons au niveau du partage les droits nécessaires à la modification, puis nous vérifions que NTFS autorise Juliana sur son répertoire personnel. Lors d'un accès SMB, les deux contrôles s'appliquent : une opération doit être autorisée par le partage **et** par NTFS. Par exemple, `Modification` sur NTFS associé à `Lecture` sur le partage ne permet pas de créer un fichier depuis le réseau. À l'inverse, un partage autorisant la modification ne contourne pas un refus NTFS.

### Question 24 — Lecture de la matrice

Pour `Infrasys-Ressources`, Michel suit le chemin `mgiorgi → G_Infrasys → DL_Infra_Ressources_ro → Lecture et exécution`. Luc suit aussi ce chemin de lecture ; son appartenance à `G_Infrasys_Responsable`, lui-même membre de `DL_Infra_Ressources_rw`, ajoute le droit de modification. Nous conservons les deux appartenances : leurs autorisations s'additionnent en l'absence de refus applicable.
