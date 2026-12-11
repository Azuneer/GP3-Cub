# Situation 4 : Déploiement et sécurisation d'un bastion

> :bust_in_silhouette: Fiche rédigée par : GADONNAUD Ewen
> :mortar_board: Formation : BTS SIO 2ème année - Option SISR
> :school: Établissement : Lycée Paul-Louis Courier, Tours
> :calendar: Date : Septembre 2026

![Logo CUB](../../assets/logo_cub.png){ width="150" }

---

# Activité 1 - Réflexions préalables à l'installation d'un bastion

## Partie 1 : Bastion et rupture protocolaire

### 1. Le bastion met-il en œuvre une rupture protocolaire complète entre l'utilisateur et les ressources ?

Le bastion permet de mettre en place une rupture protocolaire en faisant un effet de rebond vers les différents protocoles. En effet, un administrateur se connecte sur le bastion, puis il est redirigé avec le bon protocole vers les serveurs ou équipements choisis.  
### 2. Les sessions utilisateur et les sessions vers les cibles sont-elles distinctes et indépendantes ? 

Une session utilisateur et une session vers les cibles sont distinctes et indépendantes de par leurs accréditations et droits d'accès. Par exemple, un utilisateur auditeur (session utilisateur) n'a accès qu'a la journalisation et pas à la session vers les cibles, qui pourrait lui être un utilisateur administrateur.
### 3. Est-il impossible techniquement d'établir une connexion directe entre l'utilisateur et la ressource

Il est techniquement possible de rendre impossible une connexion directe entre l'utilisateur et la ressource grâce à des règles de filtrages renforcées au niveau des équipements d'interconnexion. 
### 4. Le bastion est-il l'unique point d'entrée pour les accès d'administration

Le bastion n'est pas l'unique point d'entrée pour les accès d'administration, il devrait l'être dans un réseau dit sécurisé et segmenté car il agit en tant que point central d'interconnexion protocolaire entre les différents serveurs, mais, une connexion directe peut être possible si le réseau est mal configuré. 
## Partie 2  : Bastion et son positionnement dans l'architecture réseau

### 5. Le bastion est-il isolé dans une zone réseau spécifique ?

Selon les recommandations de l'ANSSI, le bastion se doit d'être isolé dans une zone réseau spécifique propre à lui même, avec un VLAN attribué spécifiquement au bastion. 
### 6. Les flux réseau entrants et sortants du bastion sont-ils documentés, contrôlés et limités aux protocoles strictement nécessaires ? 

Les flux réseau entrants et sortants du bastion peuvent être documentés et les protocoles utilisés pour s'y connecter limités au strict nécessaires, par exemple le protocole HTTPS seulement (dans le cas de Apache Guacamole) grâce à un équipement d'interconnexion .

Mais le bastion en tant que tel ne peut pas faire de filtrage protocolaire. 
### 7. Le bastion est-il intégré dans une architecture globale qui assure la traçabilité et la supervision des accès d'administration ?

Il faut et il est recommandé qu'il soit intégré dans une architecture globale qui assure une certaine cohérence de traçabilité et de supervision générale des accès d'administration.
### 8. Des mesures de continuité et de résilience sont-elles prévues pour garantir les accès critiques en cas d'indisponibilité du bastion ? 

Des mesures de continuité et de résilience doivent être prévues pour garantir les accès critiques en cas d'indisponibilité du bastion, notamment par la présence d'un WAC. Le cas inverse, le bastion constituerais un SPOF (Single Point Of Failure) et son indisponibilité entrainerait la perte d'accès aux serveurs.

# Activité 2 - Installation du bastion, gestion des utilisateurs et des connexions SSH / RDP

## Partie 1 : Modification de l'infrastructure réseau et installation du bastion

### 1. Proposer une procédure de mise en oeuvre de la nouvelle architecture intégrant des règles de filtrage (prévoir la possibilité de positionner 3 bastions)

On ajoute à la suite, un bloc vlan 51 BASTION en 192.168.3.208/29, notre Bastion0 est en 192.168.3.209/29 et le bastion1 est en 192.168.3.210/29

Notre passerelle sera la dernière adresse réseau en 192.168.3.214/29

### 2. Mettre en oeuvre l'évolution de l'infrastructure en suivant la fiche 2 BASTION_Guacamole - Installation.

Nous utilisons une machine debian 12 afin d'installer Apache Guacamole

Il nous suffis de suivre la procédure d'installation présente sur Elea.

Nous faisons une commande scp pour envoyer le fichier de script d'installation tomcat9 sur le serveur bastion0 avec la commande suivante : 

```shell
scp deploiement_tomcat9.sh etudiant@192.168.3.209:/tmp
```

et nous le lançons comme ceci :

```shell
sudo chmod +x deploiement_tomcat9.sh
sudo ./deploiement_tomcat9.sh
```

Pour se connecter, nous utilisons les identifiants de base suivants : 

ID : guacadmin
MDP : <mot de passe>

> Apache Guacamole est accessible à l'adresse https://192.168.3.209:8443/guacamole

## Partie 2 : Gestion des utilisateurs

### 3. Création du compte administrateur du bastion

Nous créons le compte `adminbastion` avec un mot de passe généré et lui attribuons tous les droits demandés, sauf le droit « Audit système ». Après avoir vérifié l'accès avec ce nouveau compte, nous supprimons le compte par défaut `guacadmin`.

![3. Création du compte administrateur du bastion](../../assets/situations/bloc3-cyber/guacamole-02-3-creation-du-compte-administrateur-du-bastion.png)

![3. Création du compte administrateur du bastion](../../assets/situations/bloc3-cyber/guacamole-03-3-creation-du-compte-administrateur-du-bastion.png)

### 4. Séparation des rôles d'administration et d'audit

Nous réservons le droit « Audit système » à un compte dédié à l'audit. Cette séparation permet de contrôler les actions d'administration de manière indépendante et d'éviter que l'administrateur soit également chargé de contrôler sa propre activité. Elle applique le principe de séparation des responsabilités demandé dans la consigne.

Le droit d'audit donne accès aux informations de suivi ; il ne faut pas le confondre avec un droit de modification des journaux.

![4. Séparation des rôles d'administration et d'audit](../../assets/situations/bloc3-cyber/guacamole-04-4-separation-des-roles-d-administration-et-d-audit.png)

### 5. Création des groupes d'utilisateurs

Nous créons les groupes `ServeursLinux` et `ServeursWindows` pour organiser les accès selon les serveurs à administrer. Pour chacun, seule la permission de créer de nouvelles connexions est activée parmi les permissions système proposées.

![5. Création des groupes d'utilisateurs](../../assets/situations/bloc3-cyber/guacamole-05-5-creation-des-groupes-d-utilisateurs.png)

### 6. Création des comptes d'administration Linux et Windows

Nous créons deux comptes distincts : `adminlinux`, membre de `ServeursLinux`, et `adminwindows`, membre de `ServeursWindows`. Ils seront utilisés respectivement pour les connexions SSH vers Linux et RDP vers Windows.



Chaque utilisateur peut créer de nouvelles connexions et modifier son propre mot de passe, sans disposer des droits d'administration générale du bastion. Les accès aux connexions sont ensuite attribués au groupe correspondant.



## Partie 3 : Gestion des sessions SSH et RDP

### Session SSH

Nous établissons la connexion vers un serveur DNS (ici, DNSR0) avec le protocole SSH, en l'ajoutant et en l'assignant à l'utilisateur adminlinux, lui même présent dans le groupe ServeursLinux

![Session SSH](../../assets/situations/bloc3-cyber/guacamole-08-session-ssh.png)

Ensuite, nous voyons les connexions présentes dans la liste de l'utilisateur adminlinux.

![Session SSH](../../assets/situations/bloc3-cyber/guacamole-09-session-ssh.png)

Mais elles ne sont pas présentes quand on se connecte avec l'utilisateur adminwindows, car aucune de ces connexions ne lui ont été affectées.

![Session SSH](../../assets/situations/bloc3-cyber/guacamole-10-session-ssh.png)

La connexion SSH depuis le bastion vers le serveur DNSR0 fonctionne correctement : 

![Session SSH](../../assets/situations/bloc3-cyber/guacamole-11-session-ssh.png)

L’écoute réalisée avec tcpdump sur le serveur Linux dns0 montre l’établissement d’une connexion entre le bastion 192.168.3.209, utilisant le port source temporaire 37974, et le serveur 192.168.3.10 sur le port TCP 22.

Les bannières « SSH-2.0-libssh2_1.10.0 » côté bastion et « SSH-2.0-OpenSSH_10.0p2 Debian-7+deb13u4 » côté serveur confirment l’utilisation du protocole SSH. Après la négociation initiale, les échanges sont chiffrés : les commandes saisies dans le terminal ne sont pas lisibles dans la capture.

![Session SSH](../../assets/situations/bloc3-cyber/guacamole-12-session-ssh.png)

L’utilisateur accède à Guacamole par une interface web en HTTP(S), selon la configuration du portail. Le composant guacd établit ensuite une session SSH distincte vers dns0 et adapte les interactions de l’utilisateur à cette session. Ce passage des échanges web à une connexion SSH constitue la rupture protocolaire.

La capture tcpdump met en évidence le côté SSH de cette architecture. Elle doit être rapprochée de l’accès web au portail pour justifier le changement de protocole.

Voici un diagramme de séquence éclaircissant le fonctionnement général du bastion lors de la connexion vers un serveur distant : 

![Session SSH](../../assets/situations/bloc3-cyber/guacamole-13-session-ssh.png)

### Session RDP

Nous configurons une connexion RDP depuis Apache Guacamole vers le serveur Windows hébergeant WAC, à l'adresse `192.168.3.5`, sur le port TCP `3389`. Cette connexion permet d'ouvrir une session Bureau à distance sur Windows ; elle est distincte de l'accès à l'interface web Windows Admin Center.

Le compte utilisateur adminlinux n'y a pas accès, car il fais partie du groupe ServeursLinux et que la connexion ne lui a pas été attribuée.

#### Observation de la rupture protocolaire avec Wireshark

Nous réalisons une capture Wireshark sur le serveur WAC avec le filtre d’affichage suivant :

```
ip.addr == 192.168.3.209 && tcp.port == 3389
```

Les paquets 10 à 12 montrent l’établissement d’une connexion TCP entre le bastion `192.168.3.209`, utilisant le port source temporaire `36428`, et le serveur WAC `192.168.3.5`, sur le port `3389`.

Les paquets 13 et 14 identifient explicitement la négociation RDP. Les échanges suivants montrent une négociation TLS 1.3, puis des données chiffrées indiquées par la mention « Application Data ». Les actions réalisées dans la session distante ne sont donc pas lisibles en clair dans cette capture.

L’utilisateur accède au portail Guacamole en HTTPS sur le port `8443`, tandis que le composant `guacd` établit une connexion RDP distincte vers WAC sur le port `3389`. Le bastion adapte les interactions web à la session RDP : c’est cette différence de protocole entre les deux connexions qui caractérise la rupture protocolaire.

La capture sur WAC confirme le côté RDP de cette architecture. Le côté HTTPS est documenté par l’accès au portail Guacamole.

![Observation de la rupture protocolaire avec Wireshark](../../assets/situations/bloc3-cyber/guacamole-14-observation-de-la-rupture-protocolaire-avec-wireshark.png)

Voici un diagramme de séquence permettant de comprendre la rupture protocolaire mise en place : 

![Observation de la rupture protocolaire avec Wireshark](../../assets/situations/bloc3-cyber/guacamole-15-observation-de-la-rupture-protocolaire-avec-wireshark.png)

#### Problème rencontré

Lors de nos premières tentatives, la connexion échoue. Le journal du service `guacd` affiche notamment :

```text
RDP server closed/refused connection: Connection failed (server unreachable?)
```

Nous rencontrons également le message suivant :

```text
RDP server closed/refused connection: Security negotiation failed (wrong security type?)
```

#### Vérification de l'accès réseau

Depuis le serveur `bastion0`, nous vérifions que le port RDP de la cible est accessible :

```bash
nc -vz -w 5 192.168.3.5 3389
```

Le résultat indique :

```text
192.168.3.5: inverse host lookup failed: Unknown host
(UNKNOWN) [192.168.3.5] 3389 (ms-wbt-server) open
```

La mention `open` confirme que la connexion TCP est possible depuis le bastion. L'avertissement concernant la résolution inverse signifie seulement que le nom associé à l'adresse IP n'a pas été trouvé. Il n'empêche pas l'accès au port RDP.

Le ping ne reçoit aucune réponse, mais cela ne suffit pas à conclure que le serveur est inaccessible : les requêtes ICMP peuvent être filtrées indépendamment du trafic RDP.

Nous vérifions également le chemin réseau :

```bash
ip route get 192.168.3.5
```

```text
192.168.3.5 via 192.168.3.214 dev ens18 src 192.168.3.209
```

Le trafic utilise donc l'interface `ens18`, l'adresse source du bastion `192.168.3.209` et la passerelle `192.168.3.214`.

#### Analyse des journaux et de la capture réseau

Nous consultons les journaux du service :

```bash
sudo journalctl -u guacd -f
```

Un avertissement attire notre attention :

```text
FreeRDP initialization may fail: The current user's home directory ("/usr/sbin") is not writable, but FreeRDP generally requires a writable home directory for storage of configuration files and certificates.
```

Nous identifions le compte utilisé par le service :

```bash
ps -eo user,group,pid,args | grep '[g]uacd'
sudo systemctl cat guacd
```

Le service est exécuté avec le compte `daemon` :

```ini
[Service]
User=daemon
ExecStart=/usr/local/sbin/guacd -f
Restart=on-abnormal
```

Nous réalisons ensuite une capture pendant une nouvelle tentative RDP :

```bash
sudo tcpdump -i any -nn -s 0 -X 'host 192.168.3.5 and tcp port 3389'
```

La capture montre l'établissement de la connexion TCP (`SYN`, `SYN-ACK`, `ACK`), puis l'envoi de 50 octets par le bastion et une réponse de 19 octets par Windows. Le bastion initie ensuite la fermeture avec un paquet `FIN`.

Ces observations confirment que la cible répond, mais que la connexion s'interrompt au début de la négociation. La capture seule ne permet pas d'attribuer cet échec aux permissions du compte de service.

#### Correction appliquée : compte dédié au service guacd

Dans notre installation, le problème est résolu en exécutant `guacd` avec un compte dédié, disposant d'un répertoire personnel accessible en écriture pour FreeRDP.

!!! info
    Le problème ne vient pas du nom `daemon` en lui-même, mais de l'environnement et des permissions du compte de service. Le message « Security negotiation failed » peut avoir d'autres causes ; cette correction correspond au problème rencontré ici.


Nous créons le compte système `guacd`, sans connexion interactive, puis son répertoire personnel :

```bash
sudo useradd -M -d /var/lib/guacd -r -s /usr/sbin/nologin -c "Guacd User" guacd
sudo install -d -o guacd -g "$(id -gn guacd)" -m 700 /var/lib/guacd
```

Si le compte existe déjà, il ne faut pas relancer sa création. Nous pouvons vérifier ses propriétés avec :

```bash
getent passwd guacd
```

Si `/var/lib/guacd` contient déjà des fichiers créés lors d'un précédent essai, nous transférons leur propriété au compte dédié :

```bash
sudo chown -R guacd: /var/lib/guacd
```

Nous modifions ensuite le service :

```bash
sudo nano /etc/systemd/system/guacd.service
```

Dans la section `[Service]`, nous remplaçons uniquement :

```ini
User=daemon
```

par :

```ini
User=guacd
```

!!! note
    Si une configuration complémentaire a été ajoutée avec `systemctl edit guacd` pendant le diagnostic, il faut aussi la vérifier avec `systemctl cat guacd`. Un éventuel `HOME=/var/lib/guacd` peut être conservé. Si le mode debug a été activé, retirer uniquement `-L debug` de la commande `ExecStart` correspondante une fois le diagnostic terminé.


Nous rechargeons la configuration et redémarrons le service depuis une session SSH directe vers le bastion. Ce redémarrage interrompt les sessions Guacamole actives.

```bash
sudo systemctl daemon-reload
sudo systemctl restart guacd
sudo systemctl status guacd --no-pager
```

#### Vérification après correction

Nous contrôlons que le processus s'exécute désormais avec le compte `guacd` :

```bash
ps -eo user,group,pid,args | grep '[g]uacd'
```

Nous vérifions également les droits sur le répertoire :

```bash
sudo -u guacd test -w /var/lib/guacd && echo "Répertoire accessible en écriture"
```

Après cette correction, la connexion RDP depuis Guacamole vers le serveur Windows fonctionne.

#### Points à retenir si le problème se reproduit

- Tester le port TCP `3389` depuis le serveur qui exécute `guacd`, plutôt que de se limiter au ping.
- Vérifier la destination enregistrée dans la connexion Guacamole, ainsi que le compte Windows et son domaine.
- Consulter les journaux pour distinguer un problème réseau d'un échec de négociation ou d'authentification.
- Vérifier le compte de service et son accès en écriture à son répertoire personnel.
- Ne pas modifier les permissions de `/usr/sbin` pour contourner cet avertissement.

# Activité 3 - Audit, traçabilité et authentification multi-facteurs 

On créé en premier lieu le compte utilisateur "auditeur" qui aura accès aux enregistrements de sessions et historiques de connexion :



On peux à présent retrouver les logs de connexions réalisées via le bastion pour retrouver la connexion au serveur sous linux par l'administrateur "adminlinux" :

![Activité 3 - Audit, traçabilité et authentification multi-facteurs ](../../assets/situations/bloc3-cyber/guacamole-17-activite-3-audit-tracabilite-et-authentification-multi-facteurs.png)

Afin de configurer l'enregistrement vidéo automatique lors de l'ouverture de sessions, il faut utiliser la fiche de procédure numéro 4 présente sur Elea. Globallement, il faut installer l'extension et créer les chemins afin de les allouer au stockage des vidéos.

Il faut également accorder les droits administrateur au compte auditeur car, et c'est un défaut de Guacamole, il est nécessaire afin de pouvoir consulter les logs vidéos.

![Activité 3 - Audit, traçabilité et authentification multi-facteurs ](../../assets/situations/bloc3-cyber/guacamole-18-activite-3-audit-tracabilite-et-authentification-multi-facteurs.png)

Afin de mettre en place l'authentification OTP pour chaque compte, nous suivons également la fiche de procédure numéro 4.

Après configuration du TOTP, on nous demande de configurer le compte avec un authenticateur sur son téléphone pour le compte correspondant 





La connexion multi-facteurs fonctionne parfaitement. 

## Documentation technique associée

- [Debian : réseau, paquets et services systemd](../../documentation/adminsys/linux.md)
- [SSH, SCP et RDP](../../documentation/adminsys/ssh-rdp.md)
- [RAID, sauvegardes et continuité](../../documentation/adminsys/raid-sauvegarde.md)
- [IPv4, CIDR et calcul VLSM](../../documentation/reseau/adressage-vlsm.md)
- [VLAN, trunks et routage inter-VLAN](../../documentation/reseau/vlan-routage.md)
- [Bastion Apache Guacamole : architecture et accès](../../documentation/cybersecurite/guacamole.md)
- [Authentification : mots de passe, Bitwarden et TOTP](../../documentation/cybersecurite/authentification.md)
- [HTTPS, TLS et certificats](../../documentation/cybersecurite/tls.md)
