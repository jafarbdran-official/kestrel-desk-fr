---
title: "Corée du Sud : 80 000 utilisateurs sur deux sites publics de l'emploi, et la faille était un contournement de l'authentification"
date: "2026-12-27"
category: "Fuites de données"
slug: "korea-hrd-authentication-bypass"
summary: "Le Service de développement des ressources humaines de Corée, agence rattachée au ministère du Travail, a annoncé le 20 décembre que les données de 80 839 utilisateurs de ses sites Normes nationales de compétences et Banque des compétences professionnelles avaient fuité après une attaque externe sur les deux sites."
cover: "/assets/covers/korea-hrd-authentication-bypass.webp"
tags: ["Technologie", "Fuites de données"]
---

Le détail technique du communiqué est le plus important : le 18 décembre, vers 9 h 42, l'agence a détecté des signes d'une tentative externe d'accéder aux données personnelles des utilisateurs « sans passer par les procédures d'authentification habituelles ». Le problème n'était donc pas un mot de passe volé mais un chemin dans le système qui permet de lire des données sans demander au lecteur qui il est. L'agence a bloqué la route anormale immédiatement, signalé l'incident aux autorités compétentes, créé une cellule de crise et prévenu les personnes concernées par SMS et courriel le 20 décembre.

Cela signifie que c'est le type de faille qui ne laisse aucune trace dans les journaux de connexion des utilisateurs, car l'utilisateur n'a jamais fait partie de l'opération. D'où une détection qui dépend de la surveillance des motifs, non d'une plainte d'utilisateur ou d'une alerte sur un mot de passe fuité.

Qui est réellement exposé ? Non pas celui dont le mot de passe a été volé, mais celui dont le dossier est apparu dans une liste. Les neuf champs ne contiennent pas de numéro secret, mais ils suffisent à construire une image complète d'une personne : nom, âge, sexe, adresse, téléphone et poste. Ce dernier champ est le plus dangereux dans ce contexte, car ces deux sites existent pour les demandeurs d'emploi et les titulaires de certifications professionnelles. La fuite ne dit pas « voici une personne », elle dit « cette personne cherche un emploi et travaille actuellement à tel endroit ».

Il vaut la peine de savoir pourquoi ces sites comptent : les Normes nationales de compétences sont un cadre utilisé par les institutions publiques pour recruter, et la Banque des compétences rassemble certificats, formations et parcours d'une personne. Le dossier n'est pas seulement une identification, c'est un parcours professionnel complet, utilisable pour usurper une qualification ou affirmer que quelqu'un détient un certificat qu'il n'a jamais obtenu.

Ce type de données est plus dangereux dans un contexte d'emploi qu'un mot de passe, parce qu'il touche ce que son titulaire ne peut plus cacher : celui qui cherchait un emploi discrètement, sans que son employeur le sache, est désormais exposé, et celui qui occupe un poste public précis a désormais son nom et son intitulé à la portée de quiconque veut l'usurper ou construire un message d'hameçonnage crédible.

La décision dont un responsable technique d'un organisme public a besoin commence à un point : l'authentification n'est pas l'écran de connexion. Premier point : inventorier chaque chemin qui renvoie des données personnelles et demander pour chacun s'il vérifie qui demande, ou s'il compte sur le fait que le lien est inconnu. Deuxième : surveiller les requêtes qui arrivent sans session authentifiée, car leur hausse ou leur répétition selon un motif est un signal illisible dans les journaux de connexion. Troisième : réduire les champs renvoyés à ce dont l'écran a besoin, car un champ non renvoyé ne peut pas être volé. Quatrième : le moment de la notification, et l'agence a bien fait de prévenir en deux jours, car la rapidité fait la différence entre un utilisateur prêt à un message suspect et un utilisateur qui l'ouvre.

Une distinction compte : les données fuitées ne sont pas des identifiants et ne suffisent pas seules à prendre un compte. Mais elles suffisent à construire un message qui semble venir de l'agence et demande de « compléter votre profil professionnel » ou « mettre à jour votre certificat ». L'agence a dit avoir prévenu tout le monde par SMS et courriel, ce qui signifie que tout message ultérieur demandant davantage ne vient pas d'elle.

Un utilisateur touché peut faire une chose utile aujourd'hui : s'attendre à un message qui nomme précisément son poste. Un message qui connaît votre fonction actuelle et demande de « mettre à jour votre certificat » ou de « compléter votre dossier » est celui devant lequel il faut s'arrêter, pas celui qu'on ouvre vite parce qu'il paraît familier. Une agence qui a prévenu par SMS et courriel n'a besoin d'aucun autre canal ensuite.

Le contexte qui en fait un motif : deux sites publics d'un même pays, en une semaine, attaqués de deux manières différentes, l'un par des brouillons de demandes jamais déposées, l'autre par un chemin de lecture sans authentification. Les deux partagent une cause : une couche d'interface qui renvoie plus de données que nécessaire, avec plus de confiance qu'elle n'en mérite.

Et il faut dire ce que le communiqué ne dit pas : rien sur l'attaquant, rien sur la durée de sa présence, rien sur les tentatives antérieures échouées et rien sur le temps pendant lequel le chemin est resté ouvert avant le 18 décembre. L'agence dit enquêter encore sur d'éventuels dommages supplémentaires.

La leçon pratique pour qui construit aujourd'hui un service public : tout chemin qui renvoie des données personnelles doit répondre à deux questions avant la mise en ligne, qui es-tu, et pourquoi as-tu besoin de ce champ. Un chemin qui répond à la première par « personne » est une vulnérabilité qui n'a pas encore été trouvée.
