---
title: "Huit failles dans un seul produit : le serveur de communications unifiées devient un terrain de travail méthodique"
date: "2026-12-19"
category: "Vulnérabilités"
slug: "huit-failles-dans-un-seul-produit-le-serveur-de"
summary: "Le 18 décembre, l'agence américaine de cybersécurité CISA a ajouté dix failles à son catalogue des vulnérabilités réellement exploitées, dont huit dans un seul produit : MiCollab de Mitel, le serveur de communications unifiées qui fournit messagerie vocale, conférences, annuaire et intégration avec d'autres systèmes, selon l'annonce de l'agence publiée le même jour."
cover: "/assets/covers/huit-failles-dans-un-seul-produit-le-serveur-de.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Le 18 décembre, l'agence américaine de cybersécurité CISA a ajouté dix failles à son catalogue des vulnérabilités réellement exploitées, dont huit dans un seul produit : MiCollab de Mitel, le serveur de communications unifiées qui fournit messagerie vocale, conférences, annuaire et intégration avec d'autres systèmes, selon l'annonce de l'agence publiée le même jour. Les deux autres concernent le module de sauvegarde d'Acronis pour l'environnement cPanel.

La répartition elle-même est la nouvelle. Les huit ne sont pas des failles similaires au même endroit, mais réparties sur quatre composants : le service de conférence audio, web et vidéo, la messagerie vocale unifiée, le service client MiCollab et la version virtuelle de MiVoice. Quand huit failles d'un produit sont ajoutées en une seule fournée, la conclusion raisonnable n'est pas que le produit est forcément mauvais, mais que quelqu'un y travaille avec méthode : ouvrir un composant, trouver une faille, passer au suivant.

La faille qui mérite une pause n'est pas l'injection de commandes répétée, mais « identifiants intégrés au code ». Selon la description de la CISA reprise par un résumé ultérieur, le service de conférence porte un compte de service intégré au produit lui-même, ce qui permet à un attaquant sans authentification d'accéder aux fonctions de conférence, de créer et planifier des conférences et d'accéder à leurs métadonnées. Cela signifie que corriger peut ne pas suffire : les données intégrées au code sont dans chaque copie du produit, donc qui les a connues une fois les connaît dans toute copie où elles n'ont pas été changées.

La différence entre « corriger » et « gérer » apparaît ici le plus clairement. L'injection de commandes se ferme par une mise à jour, les identifiants intégrés se ferment par mise à jour, rotation et révocation, et la rotation peut ne pas suffire si le compte lui-même est intégré au produit. C'est pourquoi l'organisation qui a corrigé le jour de l'annonce peut être à l'abri de la nouvelle exploitation, et pas à l'abri du compte que l'attaquant connaissait il y a un an.

Une autre faille mérite mention car elle décrit un état de conception et non une erreur de programmation : « initialisation d'une ressource avec une valeur par défaut non sécurisée » dans le service de conférence, qui permet à un attaquant sans authentification d'exécuter un contenu malveillant préparé à l'avance. Le produit, avec sa configuration par défaut, accepte ce qu'il aurait dû refuser. Et la configuration par défaut est celle qu'utilisent la plupart des clients, parce qu'ils ne savent pas qu'il en existe une autre.

Les délais fixés par l'agence révèlent l'ordre du risque : les agences fédérales doivent traiter les failles de Mitel le 21 décembre, trois jours après l'annonce, et les deux d'Acronis le 1er janvier. La différence entre de tels délais n'est pas arbitraire : le premier vise des failles exploitables à distance et sans compte sur un appareil en bordure, le second des failles qui demandent surtout un privilège local.

Le groupe qui se croit loin est l'organisation qui considère le serveur de communications comme « un système de téléphone » et non « un système de données ». Un tel produit porte des journaux d'appels, la messagerie vocale, les annuaires des employés et parfois des intégrations avec le contrôle d'accès aux bâtiments ou une plateforme de collaboration. Et il est sur internet parce que les employés s'y connectent de l'extérieur. Donc, par sa fonction, un appareil en bordure qui porte des données internes.

La décision dont l'administrateur a besoin tient en cinq étapes. La première, déterminer si le produit est réellement utilisé et en quelle version, car beaucoup d'organisations ont hérité de serveurs de communications dont l'informatique ne sait pas qu'ils tournent encore. La deuxième, corriger avant le 21 là où c'est possible, et sinon sortir l'appareil d'internet ou le restreindre, car trois jours ne suffisent généralement pas à un cycle de changement dans une grande organisation. La troisième, chercher la trace du compte intégré : des conférences que personne n'a planifiées, des utilisateurs qu'aucune équipe n'a créés et des connexions depuis des adresses inattendues. La quatrième, faire tourner tout secret passé par l'appareil. La cinquième, lire le catalogue comme un signal sur le produit et non sur la faille : huit failles en une fournée signifient que la revue doit couvrir les quatre composants et non un seul.

Le volet Acronis mérite une courte pause, car il montre une limite importante du catalogue. Le module où se trouvent les deux failles fonctionne dans un environnement d'hébergement partagé, et ses failles élèvent des privilèges locaux. Selon la mise à jour du Centre canadien de cybersécurité le même jour, les versions touchées sont antérieures à 1.9.3.1039. Le problème : ces modules s'installent sur des serveurs où un prestataire héberge des dizaines de sites, donc une faille locale chez un prestataire signifie qu'un site compromis peut atteindre ses voisins.

La leçon générale : le catalogue n'est plus une liste de failles mais une carte de produits. Qui le lit entrée par entrée voit dix lignes ; qui le lit par produit voit deux messages : un serveur de communications qu'on inspecte avec méthode, et un module de sauvegarde exploité depuis l'intérieur d'environnements partagés. Une bonne réponse commence par le second, car elle réduit le nombre de lignes à lire dans la prochaine fournée.

Ce qui reste inconnu : qui exploite ces failles, si elles ont servi dans des attaques par rançon, et combien d'appareils infectés dans la région. Ce qui est établi, c'est qu'une grande agence de cybersécurité a vu des preuves d'exploitation de huit failles dans un seul produit, que l'une d'elles sont des identifiants intégrés qu'une mise à jour seule ne répare pas, que le délai était de trois jours, et que beaucoup d'organisations ne savent pas encore que ce serveur fait partie de leur réseau.

Plus sur ce site : les 22 failles de la CISA, la faille Cisco notée 10 et l'évasion du bac à sable de ServiceNow.

Aussi en arabe : النسخة العربية.
