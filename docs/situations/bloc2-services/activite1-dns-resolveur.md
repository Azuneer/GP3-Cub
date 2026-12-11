# Activité 1 : DNS résolveur Unbound et serveur secondaire BIND9

> :bust_in_silhouette: **Fiche rédigée par** : GADONNAUD Ewen & Rayan BOINA BOINA  
> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Septembre – octobre 2026

![Logo CUB](../../assets/logo_cub.png){ width="150" }

---
## Étape 1. Conception de l'architecture DNS de l'entreprise

### a) Schéma logique incluant le fonctionnement du service DNS

À partir du schéma logique initial, nous proposons une architecture DNS respectant les contraintes suivantes :

* Une **continuité de service** pour le **DNS récursif**, hébergé dans le **VLAN Production** (serveurs `dns0` et `dns1`).
* Une **continuité de service** pour le **DNS faisant autorité** sur le domaine `californie.cub.sioplc.fr`, hébergé dans la **DMZ** (serveurs de noms `ns0`, `ns1`).

> **Convention de nommage**
> * Serveurs **faisant autorité** sur un domaine : `ns0`, `ns1`, `ns2` (ex : `ns0.gadonnaud.eu`).
> * Serveurs **récursifs** : `dns0`, `dns1` (ex : `dns0.google.com`, `dns1.google.com`).

**Architecture retenue** : `dns0` (`192.168.3.10`) et `dns1` (`192.168.3.11`) assurent la résolution récursive dans le VLAN Production. Les serveurs `ns0` (`192.36.3.10`) et `ns1` (`192.36.3.11`) font autorité pour `californie.cub.sioplc.fr` dans la DMZ. Les adresses des serveurs faisant autorité sont confirmées par les captures et la trace de résolution présentées dans la recette.

### b) Fonctionnement du service DNS, étape par étape

Pour résoudre `ns0.californie.cub.sioplc.fr` lorsque la réponse n'est pas en cache :

1. Le client adresse sa requête récursive au résolveur configuré. L'utilisation d'un autre résolveur en cas d'indisponibilité dépend du système client et de ses délais ; le basculement doit être testé.
2. Le résolveur interroge les serveurs racine, qui fournissent une orientation vers `.fr`.
3. La délégation se poursuit vers `sioplc.fr`, puis `cub.sioplc.fr`.
4. Le serveur de la zone parente `cub.sioplc.fr` indique les serveurs `ns0` et `ns1` de `californie.cub.sioplc.fr`.
5. Un serveur faisant autorité fournit l'enregistrement `A` demandé.
6. Le résolveur transmet la réponse au client et conserve les données en cache selon leur TTL. Une requête ultérieure peut être servie depuis ce cache, sans refaire toutes les interrogations.

La récursion est le service rendu au client ; les échanges successifs du résolveur avec les serveurs faisant autorité suivent les délégations de manière itérative.

## Étape 2. Mise en place du service DNS résolveur dans le VLAN Production

Afin de mettre en place le service DNS résolveur `dns0` (avec **Unbound**) dans le VLAN Production, nous nous appuyons sur la documentation du contexte disponible à l'adresse <https://cubdocumentation.sioplc.fr>.

### a) Préparation du serveur

Sur le serveur `BLOC2-ExploitServ-DNSR0` présent sur Proxmox :

1. Affecter son interface réseau virtuelle au **Projet C** correspondant à notre **VLAN Production**.
2. Configurer l'interface réseau avec l'adressage suivant :

| Paramètre  | Valeur                                                               |
| ---------- | -------------------------------------------------------------------- |
| IP         | `192.168.3.10`                                                       |
| Masque     | `255.255.255.128` (`/25`)                                                |
| Passerelle | `192.168.3.126`                                                      |
| DNS        | `192.168.3.11` (dns1, continuité), `127.0.0.1` (le serveur lui-même) |

Le masque `/25` est confirmé par la sortie ci-dessous. La passerelle `.126` correspond au plan VLSM de référence ; sa configuration effective doit être contrôlée avec `ip route`, car elle n'apparaît pas dans `ip a`.

Vérification de l'adressage :

```bash
etudiant@dns0:~$ ip a
2: ens18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    ...
    inet 192.168.3.10/25 brd 192.168.3.127 scope global ens18
    ...
```

### Installation d'Unbound

```bash
sudo apt update
sudo apt install unbound
```

### Validation de la configuration et téléchargement des « root hints »

Notre configuration référence explicitement `/var/lib/unbound/root.hints`. Ce fichier manque lors du premier contrôle. Unbound dispose également d'informations racine intégrées : l'erreur concerne ici le chemin déclaré, et ne signifie pas qu'un téléchargement externe est toujours obligatoire.

```bash
etudiant@dns0:~$ sudo unbound-checkconf /etc/unbound/unbound.conf
/var/lib/unbound/root.hints: No such file or directory
[1790151742] unbound-checkconf[1205:0] fatal error: file with root-hints: "/var/lib/unbound/root.hints" does not exist
```

Nous téléchargeons donc la liste officielle des serveurs racines depuis l'ICANN/Internic, puis nous en donnons la propriété à l'utilisateur `unbound` :

```bash
sudo curl --fail --show-error --output /var/lib/unbound/root.hints https://www.internic.net/domain/named.cache
sudo chown unbound:unbound /var/lib/unbound/root.hints
```

### Mise en place de la journalisation

```bash
sudo touch /var/log/unbound.log
sudo chown unbound:unbound /var/log/unbound.log
```

> Note : la commande `chown` doit être exécutée avec `sudo`, sinon elle échoue (`Opération non permise`). C'est `unbound` qui écrit dans le fichier, il faut donc qu'il en soit le propriétaire.

### Redémarrage du service et constat du problème AppArmor

```bash
sudo systemctl restart unbound
sudo systemctl status unbound
```

Le service démarre, mais le journal signale une erreur d'ouverture du fichier de log :

```text
● unbound.service - Unbound DNS server
     ...
   Main PID: 1233 (unbound)
     ...
sept. 23 10:23:02 dns0 unbound[1233]: [1790151782] unbound[1233:0] error: Could not open logfile /var/log/unbound.log: Permission denied
```

Le message `Permission denied` signale un refus d'accès, mais ne permet pas à lui seul d'en attribuer la cause à AppArmor. Nous vérifions les permissions du fichier et du répertoire, puis les refus du profil :

```bash
ls -ld /var/log
ls -l /var/log/unbound.log
sudo journalctl -k -b | grep -i apparmor
```

Si le refus AppArmor est confirmé, nous autorisons uniquement le chemin nécessaire dans le profil utilisé, puis nous le rechargeons :

```bash
sudo vim /etc/apparmor.d/usr.sbin.unbound
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.unbound
```

Nous rechargons alors le service et vérifions que le journal se remplit :

```bash
sudo systemctl restart unbound
sudo cat /var/log/unbound.log
```

### Configuration relevée d'Unbound (`/etc/unbound/unbound.conf`)

Fichier de configuration de notre résolveur :

```conf
# Unbound configuration file for Debian.
#
# See the unbound.conf(5) man page.
#
# See /usr/share/doc/unbound/examples/unbound.conf for a commented
# reference config file.

# Inclusion des fichiers de configuration supplémentaires
include-toplevel: "/etc/unbound/unbound.conf.d/*.conf"


server:

    # Interface d'écoute IPv4 sur le réseau
    interface: 192.168.3.10
    interface: 127.0.0.1


    # Quels réseaux ont le droit de se servir du serveur DNS récursif
    # Ne jamais laisser son serveur récursif ouvert à tous
    #
    # allow_snoop autorise aussi les requêtes non récursives

    access-control: 192.168.3.0/24 allow_snoop
    access-control: 192.168.33.248/29 allow_snoop
    access-control: 127.0.0.0/8 allow_snoop


    # Fichier indiquant les serveurs DNS racines
    root-hints: "/var/lib/unbound/root.hints"


    # On cache la version de Unbound
    # et on augmente la sécurité

    hide-version: yes
    hide-identity: yes
    qname-minimisation: yes


    # On autorise l'IPv4
    do-ip4: yes


    # Domaine interne
    domain-insecure: "sio.lan."
    private-domain: "sio.lan."


    # Journalisation
    logfile: "/var/log/unbound.log"
    verbosity: 1
    log-queries: yes


# Serveurs DNS faisant autorité pour sio.lan.
# Cette section doit être en dehors de "server:"

stub-zone:
    name: "sio.lan."
    stub-addr: 172.16.20.10
    stub-addr: 172.16.20.11
```

Points clés de cette configuration :

* **`interface`** : le résolveur écoute sur l'adresse du VLAN Production et en localhost.
* **`access-control`** : la règle `192.168.3.0/24` couvre tous les sous-réseaux de ce bloc, pas uniquement le VLAN Production. Le réseau `192.168.33.248/29` et la boucle locale sont aussi autorisés. `allow_snoop` autorise la récursion et des requêtes non récursives ; `allow` suffit aux clients récursifs ordinaires. Ces règles sont celles relevées, à restreindre selon les flux réellement nécessaires.
* **`root-hints`** : pointe vers le fichier des serveurs racines téléchargé précédemment.
* **`hide-version` / `hide-identity`** : durcissement (ne pas divulguer la version du serveur).
* **`qname-minimisation`** : préserve la confidentialité en minimisant le nom envoyé aux serveurs parents (minimisation QNAME).
* **`domain-insecure`** : désactive la validation DNSSEC pour `sio.lan.`. **`private-domain`** exempte ce domaine du filtrage des adresses privées lorsqu’un tel filtrage est configuré ; cette directive ne crée pas de zone DNS.
* **`logfile` / `log-queries`** : journalisation des requêtes dans `/var/log/unbound.log`.
* **`stub-zone`** : le résolveur est configuré localement pour interroger `172.16.20.10` et `172.16.20.11` pour `sio.lan.`. Ce réglage ne crée pas une délégation dans la zone parente. Les paramètres DNSSEC peuvent aussi provenir des fichiers inclus : leur contenu n’est pas reproduit ici.


## Étape 3. Mise en place du serveur DNS secondaire faisant autorité

Après la configuration du résolveur Unbound, nous préparons **ns1**, un serveur DNS secondaire faisant autorité avec **BIND9** pour la zone `californie.cub.sioplc.fr`. Ce rôle est différent de celui de `dns0` : le secondaire conserve une copie de la zone obtenue auprès du serveur primaire, au lieu de résoudre les noms publics par récursion.

### 1. Identification et adressage du secondaire

| Paramètre                    | Valeur ou état de vérification                                                           |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| Nom du serveur               | `ns1.californie.cub.sioplc.fr`                                                           |
| Adresse DNS observée de ns1  | `192.36.3.11`, confirmée par le journal du primaire et la réponse finale de `dig +trace` |
| Serveur primaire de la zone  | `192.36.3.10` (`ns0`)                                                                    |
| Masque et passerelle de ns1  | À relever dans `ip a` et `ip route` ; non visibles sur les captures                      |
| Résolveurs locaux renseignés | `172.16.20.21` (contrôleur de domaine de la section) et `9.9.9.9` (Quad9)                |

### 2. Identification locale de ns1

Nous consultons `/etc/hosts`. La ligne `127.0.1.1` associe le nom complet `ns1.californie.cub.sioplc.fr` au nom court `ns1`. La ligne `127.0.0.1` conserve l'association avec `localhost`.

![dns ns1 identification locale](../../assets/situations/bloc2-services/dns-ns1-identification-locale.png)

Cette correspondance sert à la résolution locale du nom de la machine. Elle ne crée pas d'enregistrement dans la zone DNS et ne définit pas l'adresse de son interface réseau.

### 3. Déclaration de la zone secondaire

Dans `/etc/bind/named.conf.local`, nous déclarons la zone `californie.cub.sioplc.fr` avec `type slave`. La directive `masters` désigne **`192.36.3.10`** comme serveur auprès duquel récupérer la zone. Cette adresse est bien celle affichée sur la capture, distincte de `192.168.3.10`, qui correspond au résolveur `dns0`.

![dns ns1 zone secondaire](../../assets/situations/bloc2-services/dns-ns1-zone-secondaire.png)

La directive `file` indique le fichier local `/var/cache/bind/db.californie.cub.sioplc.fr` destiné à conserver la copie reçue. Les modifications de la zone se font sur le primaire, puis sont transférées au secondaire. La capture montre la déclaration, mais ne prouve pas encore qu'un transfert a abouti.

### 4. Configuration de la journalisation

Nous définissons un canal `bind_log` dans `/etc/bind/named.conf.log` :

![dns ns1 journalisation](../../assets/situations/bloc2-services/dns-ns1-journalisation.png)

| Directive visible | Fonction |
| --- | --- |
| `file "/var/log/bind.log"` | Destination des messages |
| `versions 3 size 100m` | Rotation avec trois versions archivées et un seuil de taille de 100 Mio |
| `severity info` | Messages de niveau information et niveaux plus importants |
| `print-category yes` | Affichage de la catégorie |
| `print-severity yes` | Affichage du niveau de gravité |
| `print-time yes` | Ajout de l'horodatage |
| `category default { bind_log; };` | Affectation des catégories sans règle spécifique à ce canal |

Cette configuration ne démontre pas à elle seule que le fichier reçoit des messages, ni que chaque requête DNS est journalisée. Les droits d'écriture et les éventuelles restrictions AppArmor restent à contrôler.

### 5. Inclusion du fichier de journalisation

Dans `/etc/bind/named.conf`, nous ajoutons l'inclusion de `/etc/bind/named.conf.log`. La capture montre également les inclusions de `named.conf.options`, `named.conf.local` et `named.conf.root-hints`.

![dns ns1 inclusion configuration](../../assets/situations/bloc2-services/dns-ns1-inclusion-configuration.png)

L'inclusion permet à BIND de lire la configuration de journalisation lors du chargement de sa configuration générale. La simple création du fichier séparé ne suffirait pas sans cette référence.

### 6. Délégation depuis la zone parente

Sur le serveur faisant autorité pour `cub.sioplc.fr`, nous ajoutons les enregistrements `NS` qui délèguent `californie.cub.sioplc.fr` à ses deux serveurs de noms :

![dns delegation californie](../../assets/situations/bloc2-services/dns-delegation-californie.png)

Les lignes `ns0.californie IN A 192.36.3.10` et `ns1.californie IN A 192.36.3.11` fournissent leurs adresses dans la zone parente. Ces données de raccordement, ou **glue records**, permettent d'atteindre des serveurs dont les noms appartiennent à la zone déléguée. Le commentaire « délégation Anvers » visible sur la capture est un reste de modèle : les enregistrements concernent bien Californie.

Nous vérifions ensuite la configuration et le chargement des zones primaires avec `named-checkconf -z`, puis demandons le rechargement du service :

![dns zone parente validation](../../assets/situations/bloc2-services/dns-zone-parente-validation.png)

La sortie affiche `cub.sioplc.fr/IN: loaded serial 2026100802`, sans erreur visible. Cette validation concerne la zone parente sur cette machine ; elle ne constitue pas à elle seule une preuve du transfert vers le secondaire de Californie.

### Bilan de la configuration

Les captures montrent la déclaration de la zone secondaire, les réglages de journalisation et la délégation depuis la zone parente. Les journaux de transfert et le parcours de résolution sont analysés dans la recette ci-dessous.

## Recette de validation de la situation

Les trois premiers tests concernent Unbound sur `dns0` (`192.168.3.10`). Les tests suivants portent sur le transfert BIND9 et la délégation de la zone Californie. Les sorties sont conservées comme observations de la maquette, sans présenter les vérifications complémentaires comme déjà exécutées.

### Test 1 — Résolution récursive d'un nom public

```bash
dig A google.fr @192.168.3.10
```

Ce que renvoie le serveur :

```text
; <<>> DiG 9.20.26-1~deb13u1-Debian <<>> A google.fr @192.168.3.10
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 32612
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;google.fr.                     IN      A

;; ANSWER SECTION:
google.fr.              299     IN      A       172.217.20.35

;; Query time: 0 msec
;; SERVER: 192.168.3.10#53(192.168.3.10) (UDP)
;; WHEN: Wed Sep 23 10:28:31 CEST 2026
;; MSG SIZE  rcvd: 54
```

**Analyse** : le serveur répond `NOERROR` avec l’enregistrement `A` attendu dans cette sortie. Le drapeau `rd` indique une demande de récursion et `ra` annonce sa disponibilité. Ce test confirme qu’une réponse est fournie au client ; il ne prouve pas un parcours complet des serveurs racine à cet instant, car le cache peut avoir été utilisé.

### Test 2 — Requête sur un nom inexistant (réponse négative)

```bash
dig A 8.8.8.8 @192.168.3.10
```

Ce que renvoie le serveur :

```text
; <<>> DiG 9.20.26-1~deb13u1-Debian <<>> A 8.8.8.8 @192.168.3.10
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 19338
;; flags: qr rd ra ad; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;8.8.8.8.                       IN      A

;; AUTHORITY SECTION:
.                       3569    IN      SOA     a.root-servers.net. nstld.verisign-grs.com. 2026092300 1800 900 604800 86400

;; Query time: 64 msec
;; SERVER: 192.168.3.10#53(192.168.3.10) (UDP)
;; WHEN: Wed Sep 23 10:28:58 CEST 2026
;; MSG SIZE  rcvd: 111
```

**Analyse** : la commande demande un enregistrement `A` pour le nom littéral `8.8.8.8.`, et non le nom associé à l’adresse IP. La réponse observée est `NXDOMAIN`. La SOA racine accompagne la réponse négative ; elle ne prouve pas un échange direct avec la racine pendant ce test. Le drapeau `ad` indique que le résolveur annonce cette réponse comme validée selon sa politique DNSSEC. Une recherche inverse utiliserait `dig -x 8.8.8.8`.

### Test 3 — Traçabilité des requêtes dans le journal

```bash
sudo cat /var/log/unbound.log
```

Ce que renvoie le journal :

```text
[1790152072] unbound[1418:0] notice: init module 0: subnetcache
[1790152072] unbound[1418:0] notice: init module 1: validator
[1790152072] unbound[1418:0] notice: init module 2: iterator
[1790152072] unbound[1418:0] info: start of service (unbound 1.22.0).
[1790152106] unbound[1418:0] info: 192.168.3.10 google.fr. A IN
[1790152107] unbound[1418:0] info: generate keytag query _ta-4f66-9728. NULL IN
[1790152111] unbound[1418:0] info: 192.168.3.10 google.fr. A IN
[1790152138] unbound[1418:0] info: 192.168.3.10 8.8.8.8. A IN
```

**Analyse** : les requêtes issues de `192.168.3.10` (`google.fr. A`, `8.8.8.8. A`) sont bien journalisées. La journalisation est opérationnelle, ce qui permet une supervision et une analyse des requêtes reçues par le résolveur.

### Test 4 — Transfert de zone entre ns0 et ns1

Nous consultons les événements avec :

```bash
tail -f /var/log/bind.log
```

**Sur le secondaire `ns1` :**

![dns ns1 transfert reussi](../../assets/situations/bloc2-services/dns-ns1-transfert-reussi.png)

Une première ligne à 10:47 signale `SERVFAIL` depuis le primaire. À 11:00, le secondaire reçoit une notification, lance le transfert depuis `192.36.3.10` et affiche `Transfer status: success`, puis `Transfer completed` pour le numéro de série **`2026100801`**. Le transfert ultérieur est donc réussi malgré l’erreur antérieure.

**Sur le primaire `ns0` de Californie :**

![dns ns0 transfert axfr](../../assets/situations/bloc2-services/dns-ns0-transfert-axfr.png)

Le journal montre un transfert **AXFR** vers `192.36.3.11`, avec le même numéro de série `2026100801` : `AXFR started`, puis `AXFR ended`, avec **6 enregistrements** transférés. Les deux journaux concordent pour ce transfert complet.

Les messages `network unreachable` concernent des destinations IPv6. Ils restent à examiner si IPv6 doit fonctionner, mais ne remettent pas en cause le transfert IPv4 réussi affiché ici. Les événements prouvent une activité du service ; ils ne remplacent pas un contrôle de son état actuel avec `systemctl status bind9`.

### Test 5 — Parcours des délégations avec dig +trace

Depuis `dns0`, nous lançons une trace vers `ns0.californie.cub.sioplc.fr`. Le résolveur configuré (`dns1`, `192.168.3.11`) fournit la liste initiale des serveurs racine ; ensuite **dig interroge lui-même les serveurs successifs**. Ce test ne correspond donc pas à une unique requête récursive confiée à Unbound.

```bash
dig +trace ns0.californie.cub.sioplc.fr
```

Résultat de la commande :

```text
; <<>> DiG 9.20.26-1~deb13u1-Debian <<>> +trace ns0.californie.cub.sioplc.fr
;; global options: +cmd
.                                             86190 IN NS     e.root-servers.net.
.                                             86190 IN NS     f.root-servers.net.
.                                             86190 IN NS     g.root-servers.net.
.                                             86190 IN NS     h.root-servers.net.
.                                             86190 IN NS     i.root-servers.net.
.                                             86190 IN NS     j.root-servers.net.
.                                             86190 IN NS     k.root-servers.net.
.                                             86190 IN NS     l.root-servers.net.
.                                             86190 IN NS     m.root-servers.net.
.                                             86190 IN NS     a.root-servers.net.
.                                             86190 IN NS     b.root-servers.net.
.                                             86190 IN NS     c.root-servers.net.
.                                             86190 IN NS     d.root-servers.net.
.                                             86190 IN RRSIG  NS 8 0 518400 20261021050000 20261008040000 8763 . IAGiFjajVDZHvj5SWyZ/Q3IY+9rQB3hFsZ7JCg661KHAprd8eVFeAPgG raw10ihS58nDWM7z/DQ8bHGj7rSHmhwWGQvmtAQSOyV4AoGLxbe7Ry5D /Sff505lQZ6CrhfoEYA9KF+hMzL+ANil98bZ+ry6ydbXkmDX+HOU3b10 qQA6fa5nUXJJs/uHiD83Epd5OZsDjhOqhngatt6GYoYosha0rszUpo+l FPYPG53eMVJ5mDViYoPAyYOrsE4VeBNzpjubJqgB3ZpS4J+EdO7dmcqw 95If0g1H4yg0JA5firZJVoIzhG0KWG60/2CboATuAwcNF8T1d8ETW68c Dxfiig==
;; Received 525 bytes from 192.168.3.11#53(192.168.3.11) in 0 ms

;; UDP setup with 2001:500:9f::42#53(2001:500:9f::42) for ns0.californie.cub.sioplc.fr failed: network unreachable.
;; no servers could be reached
;; UDP setup with 2001:500:9f::42#53(2001:500:9f::42) for ns0.californie.cub.sioplc.fr failed: network unreachable.
;; no servers could be reached
;; UDP setup with 2001:500:9f::42#53(2001:500:9f::42) for ns0.californie.cub.sioplc.fr failed: network unreachable.
;; UDP setup with 2001:500:1::53#53(2001:500:1::53) for ns0.californie.cub.sioplc.fr failed: network unreachable.
;; UDP setup with 2001:7fe::53#53(2001:7fe::53) for ns0.californie.cub.sioplc.fr failed: network unreachable.
fr.                                          172800 IN NS     d.nic.fr.
fr.                                          172800 IN NS     f.ext.nic.fr.
fr.                                          172800 IN NS     g.ext.nic.fr.
fr.                                           86400 IN DS     65381 13 2 8163ABF45792942CF4EE38CCA31F6A6832FCDC6D402338FC68782769 0C4132F6
fr.                                           86400 IN RRSIG  DS 8 1 86400 20261021050000 20261008040000 8763 . jlh6OeRMvl81p3Np0qhBg4dCkQ1QTZq50e4/VdTCQ/6sNdlNKxXOQitZ oX8LFj3DdrO6aJAyHcJKneG/8u4pIW9qnYA7nZuxo1Zpu8PNo8kN0o4b LYKa/WO99RJdcCnMwc/bubyv00dtragSgFEK3a5/l82a0FT7UxQupt20 yyucBdZHEeWhCd252NsJv8P7tTtqymHPPPHfndRwjP80BAba1gFtxnLL GCd790T1j3AgMC6Y6bncCr5u6+nOO7M5vPz/DAkPK84DfL7CUAD5Dd87 RN3ctifQYwJU79+ruWJsIWz88xvTpXjGw7l8zxRyUGhvY+dk14UCHGSh csFrrw==
;; Received 608 bytes from 192.33.4.12#53(c.root-servers.net) in 20 ms

sioplc.fr.                                     3600 IN NS     ns15.ovh.net.
sioplc.fr.                                     3600 IN NS     dns15.ovh.net.
sioplc.fr.                                     3600 IN DS     24611 8 2 9D63CBAB3DF55CFA1D6433A90771E0579468A8029DFE849172B3632A FC612BFC
sioplc.fr.                                     3600 IN RRSIG  DS 13 2 3600 20261017233712 20261001093356 1580 fr. jZ0CfZtlX52IJ5UIz7m8grL0uJ1bKPjvYdtbmWa+ZOuAlrxm4VFPXQQo z71+RAF6vg2IP4my481AqMtzVt0yMg==
;; Received 277 bytes from 194.0.9.1#53(d.nic.fr) in 8 ms

;; UDP setup with 2001:41d0:d00:f400::2#53(2001:41d0:d00:f400::2) for ns0.californie.cub.sioplc.fr failed: network unreachable.
cub.sioplc.fr.                                 3600 IN NS     ns0.cub.sioplc.fr.
PF8ITEN1TLK40DTNS63MQ6SOQGGUSR6L.sioplc.fr.      60 IN NSEC3  1 0 0 - RI8O3F0VNAN3H4KNT4MR4AGM6BGNUBRO NS
PF8ITEN1TLK40DTNS63MQ6SOQGGUSR6L.sioplc.fr.      60 IN RRSIG  NSEC3 8 3 60 20261029110619 20260929110619 6609 sioplc.fr. Tpi6OeGm7jkaULJe6HDC8+lXxzaN+bEXX2qFHG2UZ9F73uRaWuaoUNff JMJgyq39NB8wSd2T8y0fRIHxkoYaA1VspRmul4f9Nn0eSOQ1Z3Kv7jEl neur/cgmv7OKDMBdQF+rwTnkj+SNQ+r5L4f+Oiq84JU5ccoytCSrcFCn CHI=
;; Received 375 bytes from 5.135.110.101#53(dns15.ovh.net) in 32 ms

californie.cub.sioplc.fr.                     43200 IN NS     ns0.californie.cub.sioplc.fr.
californie.cub.sioplc.fr.                     43200 IN NS     ns1.californie.cub.sioplc.fr.
;; Received 149 bytes from 192.36.250.10#53(ns0.cub.sioplc.fr) in 4 ms

ns0.californie.cub.sioplc.fr.                 43200 IN A      192.36.3.10
californie.cub.sioplc.fr.                     43200 IN NS     ns1.californie.cub.sioplc.fr.
californie.cub.sioplc.fr.                     43200 IN NS     ns0.californie.cub.sioplc.fr.
;; Received 149 bytes from 192.36.3.11#53(ns1.californie.cub.sioplc.fr) in 4 ms
```


**Analyse de la trace :**

| Étape | Observation |
| --- | --- |
| Initialisation | Liste des racines reçue de `192.168.3.11` |
| Racine → `.fr` | Réponse de `c.root-servers.net` (`192.33.4.12`) |
| `.fr` → `sioplc.fr` | Réponse de `d.nic.fr` (`194.0.9.1`) |
| `sioplc.fr` → `cub.sioplc.fr` | Réponse de `dns15.ovh.net` (`5.135.110.101`) |
| Zone parente → Californie | Réponse de `ns0.cub.sioplc.fr` (`192.36.250.10`) avec les deux serveurs `NS` |
| Réponse finale | `ns1.californie.cub.sioplc.fr` (`192.36.3.11`) fournit `ns0.californie.cub.sioplc.fr. A 192.36.3.10` |

La trace atteint la réponse finale en IPv4 malgré plusieurs tentatives IPv6 infructueuses. La présence d’enregistrements `DS`, `RRSIG` ou `NSEC3` dans cette sortie ne constitue pas, à elle seule, une validation DNSSEC complète de la zone Californie.

Le basculement automatique côté client fonctionne quand on arrête l'un des deux services des serveurs résolveurs DNS.

![dns trace reponse secondaire](../../assets/situations/bloc2-services/dns-trace-reponse-secondaire.png)
### Conclusion de la recette

| Test                                | Résultat constaté                                         | Bilan                                  |
| ----------------------------------- | --------------------------------------------------------- | -------------------------------------- |
| Résolution de `google.fr` via dns0  | `NOERROR`, réponse `A`                                    | Réponse obtenue                        |
| Nom littéral inexistant `8.8.8.8.`  | `NXDOMAIN`, SOA racine et drapeau `ad`                    | Réponse négative obtenue               |
| Journalisation Unbound              | Requêtes visibles dans `/var/log/unbound.log`             | Écriture constatée                     |
| Transfert BIND9                     | AXFR terminé, série `2026100801` sur les deux journaux    | Transfert validé à l’instant capturé   |
| Délégation et réponse du secondaire | Trace terminée sur `192.36.3.11`, réponse `A 192.36.3.10` | Parcours de résolution abouti          |
| Continuité de service               | Test de panne sur le serveur dns0                         | Fonctionne, le client prends le relai  |

## Documentation technique associée

- [Debian : réseau, paquets et services systemd](../../documentation/adminsys/linux.md)
- [TCP, UDP, ICMP et diagnostic réseau](../../documentation/reseau/protocoles-diagnostic.md)
- [AppArmor : confinement et diagnostic](../../documentation/cybersecurite/apparmor.md)
- [DNS : résolution, autorité et enregistrements](../../documentation/services/dns.md)
- [Unbound : résolveur récursif, cache et DNSSEC](../../documentation/services/unbound.md)
- [Supervision, journaux et rsyslog](../../documentation/services/supervision.md)
