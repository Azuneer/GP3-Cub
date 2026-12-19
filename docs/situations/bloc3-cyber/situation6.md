# Situation 6 · Proxy HTTP et HTTPS

> **Fiche rédigée par** : Ewen Gadonnaud  
> **Formation** : BTS SIO · SISR · 2e année  
> **Date** : 9 décembre 2026

## Filtrer les demandes HTTP

J’ai configuré les catégories du proxy Stormshield puis vérifié la réponse depuis un poste client. La page de refus identifie la catégorie du site de jeux. Le champ utilisateur reste anonyme.

![Profil de filtrage par catégorie](../../assets/situations/bloc3-cyber/situation6-3.png)

![Page de blocage reçue en HTTP](../../assets/situations/bloc3-cyber/situation6-4.png)

## Vérifier la politique HTTPS

J’ai distingué le refus sans déchiffrement, les exceptions et le trafic soumis à inspection. J’ai importé l’autorité Stormshield dans Firefox puis contrôlé le résultat depuis le navigateur.

![Profil de filtrage SSL](../../assets/situations/bloc3-cyber/situation6-7.png)

![Autorité Stormshield dans le magasin de Firefox](../../assets/situations/bloc3-cyber/situation6-8.png)

![Refus de la requête HTTPS](../../assets/situations/bloc3-cyber/situation6-9.png)

Le refus de la demande vers LinkedIn correspond à la règle de blocage sans déchiffrement. Le validateur signale que le périmètre de déchiffrement couvre le VLAN Client tandis que la règle de passage inclut aussi les VLAN Production et Administration. Le test ne permet donc pas de généraliser l’inspection aux trois réseaux.
