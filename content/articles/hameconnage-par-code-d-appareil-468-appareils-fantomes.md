---
title: "Hameçonnage par code d'appareil : 468 appareils fantômes dans 305 organisations Microsoft 365, et changer le mot de passe n'expulse pas l'attaquant"
date: "2026-12-13"
category: "Sécurité des entreprises"
slug: "hameconnage-par-code-d-appareil-468-appareils-fantomes"
summary: "Des attaquants ont enregistré 468 appareils fantômes dans des environnements Microsoft 365 de 305 organisations lors d'une campagne d'hameçonnage en novembre qui a touché 326 identités d'utilisateurs, selon des chercheurs de Huntress, dont IANS a publié les conclusions le 10 décembre."
cover: "/assets/covers/hameconnage-par-code-d-appareil-468-appareils-fantomes.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

Des attaquants ont enregistré 468 appareils fantômes dans des environnements Microsoft 365 de 305 organisations lors d'une campagne d'hameçonnage en novembre qui a touché 326 identités d'utilisateurs, selon des chercheurs de Huntress, dont IANS a publié les conclusions le 10 décembre. Ce qui compte dans cette campagne n'est pas sa taille, mais le fait que changer le mot de passe n'a pas suffi à en expulser les attaquants.

Ce sont ces petits détails qui rendent la détection possible : un appareil au nom étrange apparaît dans la liste des appareils, l'informatique ne l'a jamais enregistré, il n'est pas utilisé depuis un bureau connu, et il commence à atteindre des fichiers que son propriétaire n'a jamais ouverts. Mais détecter suppose que quelqu'un regarde et qu'il existe une liste de référence des appareils autorisés.

Wolfgang Goerlich, d'IANS, explique pourquoi la technique se répand : à mesure que les organisations adoptent des facteurs résistants à l'hameçonnage comme FIDO2, les attaquants se tournent vers d'autres voies de connexion légitimes, et le flux de code d'appareil est l'une des plus visibles. Jeff Brown, également d'IANS, ajoute que l'employé se connecte réellement sur la vraie page de Microsoft et approuve sans le savoir une session lancée par quelqu'un d'autre, et qu'une réinitialisation du mot de passe ramène l'employé au travail tandis que l'appareil de l'attaquant reste enregistré : l'employé croit l'incident terminé alors que l'équipe de sécurité n'en a aucune preuve.

IANS recommande trois mesures : restreindre l'authentification par code d'appareil là où elle n'est pas nécessaire, auditer les enregistrements d'appareils suspects, et inclure la suppression des appareils fantômes dans les procédures de réponse aux incidents. La troisième est la plus négligée en pratique, parce que la plupart des équipes traitent le compte et non l'appareil.

Ce qui rend cette classe d'attaque inquiétante, c'est qu'elle n'a besoin d'aucune vulnérabilité. Il n'y a pas de faille Microsoft à corriger ni de serveur mal configuré à réparer ; le flux fonctionne comme prévu et l'utilisateur a fait ce qu'on lui demandait. La seule défense est la politique : qui peut utiliser ce flux et qui ne peut pas. Une organisation qui ne sait pas aujourd'hui si elle l'autorise est exposée sans le savoir. Et une campagne qui a touché 305 organisations en un mois est un mécanisme automatisé, pas une opération manuelle visant une seule entreprise.

Concrètement, toute organisation utilisant Microsoft 365 devrait faire une chose cette semaine : ouvrir la liste des appareils enregistrés dans Entra ID et la comparer à ce qu'elle connaît. Tout appareil dont le titulaire et l'usage ne s'expliquent pas mérite un examen. Il faut ensuite revoir la politique d'accès conditionnel pour limiter le flux de code d'appareil aux applications qui en ont vraiment besoin, et bloquer le reste.

Pour un utilisateur ordinaire, la règle est simple : ne saisissez pas sur une page de connexion un code que quelqu'un d'autre vous a envoyé, et n'approuvez pas une session que vous n'avez pas lancée. La page de Microsoft peut être parfaitement authentique, et c'est exactement pour cela que la campagne fonctionne. La sécurité ici ne vient pas seulement de la prudence face aux liens, mais d'une question : qui a lancé ce processus ?

La leçon de fond est que la vérification en deux étapes n'est plus une garantie suffisante à elle seule. L'attaquant profite désormais du second facteur, parce qu'il ne vole pas le mot de passe : il demande à la victime de l'utiliser à sa place. C'est pourquoi la réflexion sérieuse en sécurité dépasse le mot de passe : lier la session à un appareil connu, raccourcir la durée de vie des jetons et surveiller ce qui se passe après la connexion, pas seulement avant.

Traduction automatique, non relue par un éditeur. La version arabe fait foi.
