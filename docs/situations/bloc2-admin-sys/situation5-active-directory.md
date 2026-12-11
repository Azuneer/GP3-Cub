# Situation 5 : Installation du service Active Directory

![Logo CUB](../../assets/logo_cub.png){ width="150" }

> :bust_in_silhouette: **Fiche rédigée par** : GADONNAUD Ewen  
> :mortar_board: **Formation** : BTS SIO 2ème année - Option SISR  
> :school: **Établissement** : Lycée Paul-Louis Courier, Tours  
> :calendar: **Date** : Décembre 2026

---

## Contexte et objectif

Dans le contexte CUB, l’objectif est de déployer un domaine Active Directory sur un serveur Windows Server 2025 Core, administré à distance depuis Windows Admin Center (WAC). Le domaine permet de centraliser les comptes, les ordinateurs et les stratégies de groupe. Le serveur DNS associé permet notamment aux machines de localiser le contrôleur de domaine.

Pour notre agence, le domaine utilisé est **local.californie.cub.sioplc.fr**. Le contrôleur visible dans WAC est **ServeurAD0** et le nom NetBIOS demandé est **LOCAL**.

## Partie 1 - Installation des services AD DS

### Installation des rôles

Depuis la console PowerShell ouverte sur ServeurAD0 via WAC, l’installation des rôles peut être réalisée avec :

```powershell
Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools
```

Le rôle **AD DS** fournit les services d’annuaire et le rôle **DNS** assure la résolution des noms nécessaires à Active Directory.

### Création de la forêt et promotion du serveur

Comme il s’agit d’un nouveau domaine racine, il faut créer une nouvelle forêt. La commande suivante correspond aux paramètres de l’agence. Elle demande le mot de passe de restauration DSRM de manière interactive et redémarre le serveur après confirmation :

```powershell
Install-ADDSForest `
    -DomainName "local.californie.cub.sioplc.fr" `
    -DomainNetbiosName "LOCAL" `
    -InstallDns
```

Le mot de passe DSRM demandé dans l’énoncé est `cub_007`. Il sert à la restauration des services d’annuaire ; dans un environnement réel, il doit être fort et conservé de façon sécurisée.

> **À vérifier :** aucune capture de l’installation ou de la promotion n’est présente dans la fiche d’origine. Les commandes ci-dessus documentent la procédure à appliquer ; elles ne constituent pas une preuve d’exécution.

### Délégation DNS

La zone parente `californie.cub.sioplc.fr` doit permettre de retrouver le serveur DNS faisant autorité pour `local.californie.cub.sioplc.fr`. Dans la configuration BIND visible ci-dessous, une délégation NS pointe vers **ServeurAD0**, dont l’adresse indiquée est **192.168.3.1**. Une entrée pour ServeurAD1 apparaît également, mais la ligne NS correspondante est commentée : elle ne constitue donc pas une délégation active.

![Délégation DNS](../../assets/situations/bloc2-admin-sys/ad-installation-02-delegation-dns.png)

Après modification de la zone, vérifier sa syntaxe, incrémenter son numéro de série puis recharger BIND. Les clients du domaine doivent utiliser un DNS capable de résoudre la zone AD et ses enregistrements SRV ; vérifier notamment leur configuration DNS avant de joindre le domaine.

### Vérification depuis WAC

Dans Windows Admin Center, la vue d’ensemble du serveur indique **serveurad0** et son appartenance au domaine **local.californie.cub.sioplc.fr** sous Windows Server 2025 Standard. Cette vue confirme que le serveur est accessible dans WAC et affiche le domaine, mais ne remplace pas un diagnostic complet des services AD et DNS.

![Vérification depuis WAC](../../assets/situations/bloc2-admin-sys/ad-installation-03-verification-depuis-wac.png)

Contrôles complémentaires à effectuer sur le serveur :

```powershell
Get-Service NTDS, DNS
Get-ADDomain
nslookup -type=SRV _ldap._tcp.dc._msdcs.local.californie.cub.sioplc.fr
```

## Partie 2 - Installation de RSAT

### Installation des outils d’administration

Sur ServeurWAC0, les outils d’administration AD et DNS sont installés avec PowerShell :

```powershell
Install-WindowsFeature -Name RSAT-AD-Tools, RSAT-DNS-Server -IncludeAllSubFeature
```

Le résultat `Success` et la valeur `Restart Needed : No` indiquent que cette installation s’est terminée sans redémarrage nécessaire.

![Installation des outils d’administration](../../assets/situations/bloc2-admin-sys/ad-installation-04-installation-des-outils-dadministration.png)

L’énoncé demande également les outils DHCP et GPO. Leur installation n’est pas montrée sur cette capture ; sur Windows Server, elle peut être complétée puis vérifiée ainsi :

```powershell
Install-WindowsFeature -Name RSAT-DHCP, GPMC
Get-WindowsFeature RSAT-AD-Tools, RSAT-DNS-Server, RSAT-DHCP, GPMC
```

### Intégration de ServeurWAC0 au domaine

Dans les propriétés système de ServeurWAC0, sélectionner **Domaine**, renseigner `local.californie.cub.sioplc.fr`, puis fournir les identifiants d’un compte autorisé à joindre des machines au domaine. Un redémarrage est nécessaire après une jonction réussie.

![Intégration de ServeurWAC0 au domaine](../../assets/situations/bloc2-admin-sys/ad-installation-05-integration-de-serveurwac0-au-domaine.png)

La capture montre la saisie des identifiants, mais pas le message de confirmation de jonction. La réussite et le redémarrage sont donc à vérifier sur ServeurWAC0.

## Partie 3 - Intégration du DHCP failover dans Active Directory

### Jonction des serveurs DHCP

Sur chacun des deux serveurs DHCP, la jonction au domaine peut être effectuée dans une console PowerShell administrateur :

```powershell
Add-Computer -DomainName "local.californie.cub.sioplc.fr" -Credential (Get-Credential) -PassThru -Verbose
Restart-Computer
```

Saisir les identifiants d’un compte autorisé lorsque la fenêtre apparaît. La première commande est à lancer sur **ServeurDHCP0**, puis sur **ServeurDHCP1**. Le redémarrage est nécessaire pour prendre en compte la jonction.

**ServeurDHCP0 :** le résultat `HasSucceeded : True` confirme que la demande de jonction a réussi ; le message précise qu’un redémarrage reste nécessaire.

![Jonction des serveurs DHCP](../../assets/situations/bloc2-admin-sys/ad-installation-06-jonction-des-serveurs-dhcp.png)

**ServeurDHCP1 :** le résultat est également `HasSucceeded : True`, avec le même avertissement concernant le redémarrage.

![Jonction des serveurs DHCP](../../assets/situations/bloc2-admin-sys/ad-installation-07-jonction-des-serveurs-dhcp.png)

### Autorisation des serveurs DHCP dans AD

La jonction au domaine et l’autorisation du service DHCP sont deux opérations distinctes. Sur ServeurWAC0, installer les outils DHCP si nécessaire, puis ouvrir PowerShell avec le compte du domaine autorisé :

```powershell
Install-WindowsFeature -Name RSAT-DHCP
runas /user:LOCAL\ADM-SRV-00 powershell
```

Dans la nouvelle fenêtre, `whoami` confirme l’utilisation de `local\adm-srv-00`. Les serveurs sont ensuite autorisés :

```powershell
Import-Module DhcpServer
Add-DhcpServerInDC -DnsName "ServeurDHCP0.local.californie.cub.sioplc.fr" -IPAddress 192.168.3.3
Add-DhcpServerInDC -DnsName "ServeurDHCP1.local.californie.cub.sioplc.fr" -IPAddress 192.168.3.4
Get-DhcpServerInDC
```

La commande de vérification affiche les deux noms et adresses : leur autorisation est bien enregistrée dans l’AD.

![Autorisation des serveurs DHCP dans AD](../../assets/situations/bloc2-admin-sys/ad-installation-08-autorisation-des-serveurs-dhcp-dans-ad.png)
### Vérification RPC

Lors de l’autorisation, un avertissement **RPC 1722** indique que la demande de vérification immédiate auprès de chaque serveur DHCP a échoué. Cela ne remet pas en cause leur inscription dans l’AD, mais la prise en compte par les services DHCP reste à vérifier.

Depuis WAC, les tests suivants retournent tous deux `TcpTestSucceeded : True` :

```powershell
Test-NetConnection 192.168.3.3 -Port 135
Test-NetConnection 192.168.3.4 -Port 135
```

Le port TCP 135 est donc accessible depuis WAC sur les deux serveurs. Ce résultat ne garantit pas que toute la communication RPC fonctionne : les ports RPC dynamiques et les règles de pare-feu peuvent aussi intervenir.

![Vérification RPC](../../assets/situations/bloc2-admin-sys/ad-installation-09-verification-rpc.png)


