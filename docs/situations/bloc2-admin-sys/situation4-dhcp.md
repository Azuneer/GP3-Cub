# Situation 4 · DHCP sous Windows Server Core

> **Fiche rédigée par** : Ewen Gadonnaud  
> **Formation** : BTS SIO · SISR · 2e année  
> **Date** : Novembre 2026

## Du serveur au poste client

Depuis Windows Admin Center, j’ai administré le rôle DHCP de Windows Server 2025 en PowerShell. Après activation de l’étendue Clients, j’ai renouvelé le bail du poste Windows puis rapproché les informations affichées par le client et par DHCP1.

![Administration du serveur dans Windows Admin Center](../../assets/situations/bloc2-admin-sys/situation4-dhcp-2.png)

![Configuration reçue par le poste après renouvellement](../../assets/situations/bloc2-admin-sys/situation4-dhcp-5.png)

![Bail actif côté serveur](../../assets/situations/bloc2-admin-sys/situation4-dhcp-6.png)

Les deux relevés indiquent la même adresse, `192.168.3.131`. Le bail confirme l’attribution de l’adresse. La passerelle distribuée doit être corrigée séparément.

## Deux configurations de redondance

J’ai comparé le partage de charge et le mode de secours à chaud. En actif/actif, les deux serveurs se répartissent les demandes. En actif/passif, le serveur de secours garde une réserve d’adresses.

![Partenariat de partage de charge](../../assets/situations/bloc2-admin-sys/situation4-dhcp-8.png)

![Partenariat de secours à chaud dans PowerShell](../../assets/situations/bloc2-admin-sys/situation4-dhcp-10.png)

Dans les deux essais, le partenariat passe à l’état `Normal`. Ce relevé mesure l’état de la réplication en fonctionnement nominal. Un essai avec arrêt du serveur actif mesurerait la continuité du service.
