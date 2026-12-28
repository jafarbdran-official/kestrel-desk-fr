---
title: "742 000 réservations sur le serveur de l’attaquant : les données de Frontier sont sorties par une vieille porte"
date: "2026-12-17"
category: "Fuites de données"
slug: "742-000-reservations-sur-le-serveur-de-l-attaquant-les"
summary: "À la mi-septembre, des chercheurs de Cybernews observaient un serveur resté ouvert sur internet. En ouvrant ses fichiers, ils ont trouvé neuf fichiers CSV contenant des réservations de Frontier Airlines : plus de 742 000 réservations, la plus ancienne de 2018, la plus récente de septembre 2026. Les fichiers n'étaient pas sur les systèmes de la compagnie. Ils se trouvaient sur un serveur contrôlé par l'attaquant."
cover: "/assets/covers/742-000-reservations-sur-le-serveur-de-l-attaquant-les.webp"
tags: ["Technologie", "Fuites de données"]
---

Ce détail change la lecture de l'incident. Dans la plupart des failles, le communiqué de l'entreprise nous dit ce qui a été pris et quand. Ici, la preuve se trouve chez l'autre partie : code d'exploit, scripts de connexion et fichiers de réservation au même endroit. Le serveur a été observé fermé le 25 septembre. Frontier a été informée le 2 octobre. La compagnie n'a ni confirmé ni démenti le récit des chercheurs.

### Ce que contenaient les fichiers

La liste des champs est lourde : noms complets, numéros de téléphone et adresses électroniques, adresses personnelles, références de réservation, aéroports de départ et d'arrivée, horodatages de réservation et de modification, et dans certains dossiers des données complètes de carte de paiement plutôt que les quatre derniers chiffres.

Cette combinaison est le vrai risque, pas le chiffre du titre. Une carte complète ouvre la porte à la fraude au paiement. Un itinéraire authentique ouvre une seconde porte : un message qui semble venir de la compagnie, cite une vraie référence de réservation et demande à un passager de confirmer ses informations avant un « vol annulé » ou une « réaffectation ». Les deux fraudes se nourrissent, et c'est pourquoi la compagnie met en garde ses passagers contre une campagne d'hameçonnage depuis novembre.

Il vaut aussi d'être précis : 742 000 dossiers de réservation ne sont pas 742 000 passagers. Une réservation peut porter plusieurs voyageurs, et un fichier est dupliqué chaque fois qu'une réservation est modifiée. Frontier n'a pas dit combien de cartes ni combien de passagers sont concernés.

### Comment l'attaquant est entré

Le matériel d'exploit sur le serveur dessine une chaîne qui se lit à l'envers. L'attaquant a utilisé des secrets d'un fichier web.config qui semble avoir fuité, a forgé un cookie de connexion et contourné l'authentification. Cela a permis un envoi de fichier malveillant, utilisé pour exploiter une faille connue d'exécution de code à distance dans d'anciennes versions du système de gestion de contenu Umbraco, référencée CVE-2019-25137. La version à laquelle le code renvoie a atteint sa fin de vie en septembre 2023.

Au bout de la chaîne, l'attaquant a installé un shell web déguisé en point d'API légitime. C'est la partie la plus instructive techniquement. La porte n'a pas été ouverte par un jour zéro. Elle a été ouverte par une vieille clé, une fenêtre connue et un système que plus personne ne corrigeait, posé à la lisière où il rencontrait internet.

### Pourquoi la carte complète s'y trouvait

La question technique à poser à la compagnie est pourquoi des données complètes de carte se trouvaient dans un système de réservation. Les grands commerçants conservent normalement des jetons de paiement chez le processeur, si bien que le moteur de réservation voit une référence sans valeur si elle fuit. Qu'une carte complète arrive dans les fichiers de réservation signifie soit que le chemin de paiement passait par un système qui la stockait, soit que d'anciens dossiers sont restés là où ils ne devaient pas. Tout audit qui suit devrait commencer là et non au nombre de dossiers.

Il en va de même pour la gestion des actifs. La chaîne d'entrée n'avait pas besoin d'une faille nouvelle. Il lui fallait un système en fin de vie encore en service, un fichier de configuration contenant des secrets que personne n'avait renouvelés, et un chemin d'envoi que personne n'avait restreint. Chacun de ces points coûte peu à corriger, et chacun seul aurait brisé la chaîne.

Pour l'échelle : les incidents aux chiffres plus grands n'ont pas toujours été pires. British Airways en 2018 a touché environ 380 000 cartes, easyJet en 2020 environ neuf millions de clients, Cathay Pacific 9,4 millions de passagers. La différence est que le premier portait des données de paiement et les autres pas de cartes à cette échelle. Le nombre de dossiers attire le titre ; le type de donnée décide du dommage.

Le vide réglementaire aggrave cela. Les États-Unis n'ont pas de loi fédérale unique de notification des failles, seulement des lois d'État aux seuils différents. Un passager peut donc ne jamais apprendre que sa carte était dans ces fichiers, sauf si un message d'hameçonnage citant sa référence de réservation arrive d'abord.

### Contexte inconfortable

Frontier n'a pas eu une année tranquille. La compagnie fait face à des contentieux regroupés sur des failles de mai et juin ayant exposé les données d'au moins 11 482 personnes, dont des numéros de sécurité sociale. Le 2 octobre, elle a publié une notification distincte sur sa base de données de service client, qui comprenait des numéros de permis de conduire. En novembre, elle a averti ses passagers de messages d'hameçonnage portant de vraies données de réservation.

Aucun lien entre les trois n'a été établi. La séquence dit tout de même quelque chose de l'exposition : une compagnie à très bas coûts d'environ 170 appareils et plus de 3,7 milliards de dollars de revenus l'an dernier, qui gardait des données complètes de carte dans son système de réservation tout en exploitant un système de contenu en fin de vie à sa lisière.

### Ce qu'on peut réellement conclure

Les enquêteurs demandent généralement si l'entreprise a découvert l'intrusion elle-même. Il n'y a pas de réponse claire. Les chercheurs ont noté que les URL et fichiers internes cités dans le matériel de l'attaquant n'étaient plus accessibles au moment de leur enquête, ce qui ne prouve rien dans un sens ni dans l'autre.

Ce qui est établi, c'est que le serveur est resté ouvert dix jours après la découverte. Dans cette fenêtre, n'importe qui pouvait copier les mêmes fichiers. Toute réponse à l'incident doit donc supposer que les données sont sorties plus d'une fois, et que fermer le serveur a mis fin à l'étalage public et non à la diffusion.

Pour quiconque a volé avec Frontier ces huit dernières années, les gestes habituels ne suffisent plus : surveiller le relevé de carte, remplacer une carte enregistrée dans le compte, et traiter tout message citant une référence de réservation correcte comme un avertissement et non comme une preuve. Le numéro de référence n'est plus une marque de confiance. C'est la matière de la campagne.

La question plus large reste à la compagnie : combien de cartes, quels passagers, et pourquoi aucun communiqué à ce jour.

Ailleurs sur ce site : la faille de Pizza Hut Japon, la faille de CDS Superstores et la faille de la plateforme Yotpo.
