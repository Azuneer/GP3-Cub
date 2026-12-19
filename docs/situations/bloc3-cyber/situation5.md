# Situation 5 · Filtrage protocolaire Stormshield

> **Fiche rédigée par** : Ewen Gadonnaud  
> **Formation** : BTS SIO · SISR · 2e année  
> **Date** : Décembre 2026

## Organiser les règles

J’ai séparé les flux d’administration du pare-feu, les services accessibles depuis les réseaux internes et la synchronisation horaire. L’ordre des règles détermine la décision appliquée au trafic.

![Table de filtrage avant réorganisation](../../assets/situations/bloc3-cyber/situation5-1.png)

![Règles organisées par usage sur le pare-feu Stormshield](../../assets/situations/bloc3-cyber/situation5-2.png)

## Recette sur la maquette

| Test | Observation |
| --- | --- |
| R01 · Administration HTTPS | Accès restreint depuis le poste de contrôle. |
| R02 · Accès depuis une source non autorisée | Refus observé après désactivation de la règle implicite concernée. |
| R03 · Services internes | Accès HTTP, HTTPS et SSH obtenu depuis le sous-réseau testé. |
| R04 · Synchronisation horaire | Réponse NTP reçue depuis le VLAN Production. |
