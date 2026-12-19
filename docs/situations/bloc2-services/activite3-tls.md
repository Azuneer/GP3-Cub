# Activité 3 · Analyse des échanges et certificats TLS

> **Fiche rédigée par** : Ewen Gadonnaud  
> **Formation** : BTS SIO · SISR · 2e année  
> **Date** : 26 novembre 2026

## Distinguer confidentialité et confiance

À partir des échanges observés dans Wireshark sur la maquette, j’ai étudié la différence entre le trafic en clair et les échanges protégés par TLS. Même si la connexion est chiffrée, le navigateur doit pouvoir vérifier l’identité du serveur.

![Avertissement de confiance dans le navigateur de test](../../assets/situations/bloc2-services/activite3-tls-6.png)

## Configurer les deux sites Apache

J’ai comparé les empreintes des clés publiques pour associer chaque certificat à sa clé privée, puis installé les certificats signés par la PKI Stormshield sur les deux hôtes virtuels Apache.

| Contrôle | Résultat observé |
| --- | --- |
| Correspondance des clés et des certificats | Les empreintes concordent pour chaque paire. |
| Syntaxe des configurations Apache | Les deux contrôles indiquent `Syntax OK`. |
| Rechargement des services | Les deux instances restent actives. |
| Identité présentée localement | OpenSSL restitue le nom du site interrogé et l’autorité interne. |

Le contrôle local vérifie le certificat présenté. La confiance du navigateur dépend aussi de la présence de l’autorité dans son magasin de certificats.
