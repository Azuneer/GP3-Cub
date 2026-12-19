# Étude · Capacité utile et redondance RAID

> **Fiche rédigée par** : Ewen Gadonnaud  
> **Formation** : BTS SIO · SISR · 2e année  
> **Date** : 2026–2027

## Choisir une organisation de disques

Pour un NAS équipé de douze disques de 1 To, j’ai comparé la capacité utile théorique avec un objectif de 10 To et une exigence de tolérance aux pannes.

| Organisation | Capacité utile | Conséquence d’une panne |
| --- | --- | --- |
| RAID 0 | 12 To | La perte d’un disque compromet le volume. |
| Six paires en miroir | 6 To | Chaque paire supporte la perte d’un disque. |
| RAID 5 | 11 To | La parité distribuée permet de reconstruire les données après la perte d’un disque. |

Le RAID 5 satisfait la capacité demandée avec une tolérance à une panne. Le remplacement à chaud dépend du matériel. La redondance ne remplace pas une sauvegarde indépendante.
