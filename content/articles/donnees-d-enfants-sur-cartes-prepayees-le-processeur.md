---
title: "Données d’enfants sur cartes prépayées : le processeur que personne ne veut nommer"
date: "2026-12-17"
category: "Fuites de données"
slug: "donnees-d-enfants-sur-cartes-prepayees-le-processeur"
summary: "Le 12 décembre, un processeur de cartes tiers a informé HyperJar, qui émet des cartes prépayées pour les moins de 16 ans liées au compte d'un parent, que ses données clients avaient été compromises. L'entreprise a suspendu les paiements et les virements par carte, puis a écrit à tous ses clients le 14 décembre. Elle n'a pas dit combien de personnes sont touchées et n'a pas nommé le processeur compromis."
cover: "/assets/covers/donnees-d-enfants-sur-cartes-prepayees-le-processeur.webp"
tags: ["Technologie", "Fuites de données"]
---

Les données concernées, telles que l'entreprise l'a confirmé à The Register et telles que les copies du courriel chez les clients le montrent : noms, adresses postales et électroniques, numéros de téléphone et certaines données de carte qui, selon le courriel, incluent le numéro et la date d'expiration. HyperJar affirme n'avoir trouvé aucune preuve d'accès aux CVV ni aux codes PIN, et que la date de naissance d'un enfant ne figurait pas parmi les données.

Cette dernière assurance mérite un second regard. Le courriel soutient que, la date de naissance n'ayant pas été touchée, les données d'un enfant « ne peuvent pas être identifiées comme appartenant à un enfant ». Cela peut tenir dans certains systèmes, mais signifie peu quand les données sont le nom d'un enfant, son adresse et un numéro de carte émis dans le cadre d'un produit conçu pour des enfants. Le lien tient à la nature du produit, pas à un champ de date de naissance.

### Ce que vaut encore un numéro de carte sans CVV

Le CVV manquant réduit le risque ; il ne l'annule pas. Un numéro de carte avec une date d'expiration suffit pour certaines tentatives sans carte chez des commerçants qui n'imposent pas le code, et suffit pour un ciblage convaincant : un message portant le nom et le numéro, demandant de « confirmer » d'autres informations. Et comme les titulaires ici sont des enfants, la personne réellement visée est le parent, qui détient le compte et l'adresse électronique.

Le volet argent est distinct du volet données, et cette distinction compte. Les fonds des comptes HyperJar sont détenus par un établissement de monnaie électronique régulé et ne sont pas affectés, selon l'entreprise, et tout paiement non autorisé est remboursé intégralement. Un remboursement ne rend pas des données déjà sorties.

### Comment un processeur tombe

Un processeur n'est pas une seule boîte. Derrière se trouvent des API marchands, des panneaux d'administration, des fichiers de paiement par lots déplacés selon un calendrier et des sous-traitants qui exploitent un maillon de la chaîne. Chaque maillon est une porte, et la plupart ne reçoivent jamais l'examen de sécurité que reçoit la surface visible du client. Quand un processeur est compromis, l'attaquant ne reçoit pas les données d'un marchand. Il reçoit une table qui relie la carte au marchand et à la date.

Le cas espagnol porte aussi une demi-bonne histoire. Redsys a déclaré n'avoir détecté aucune activité frauduleuse résultant de l'incident, tandis que la presse rapportait des tentatives de paiement frauduleuses de 200 à 300 millions d'euros détectées et bloquées. Détecter et bloquer, c'est la différence entre une faille gérée et une qui se transforme en pertes directes.

### Un processeur, tout ce qui est derrière

L'avis ne nomme pas le processeur, et il n'y a aucune raison technique de le taire. Mais l'incident n'est pas seul cette semaine. Le 11 décembre, trois compagnies aériennes ont révélé des failles causées par une intrusion chez un prestataire de paiement partagé, APEXX : Ryanair avec environ 500 000 clients, Jet2 avec environ 75 000 et Virgin Atlantic avec environ 100. En Espagne, Redsys, le principal processeur de paiements du pays, a révélé une attaque repérée le 30 novembre, et la presse locale a avancé environ 500 000 cartes, 397 000 nationales et 103 000 internationales.

C'est le schéma. Le marchand durcit sa propre porte, le processeur détient les données de milliers de marchands, et quand un processeur tombe, des marques sans rien en commun tombent avec lui. Le consommateur reçoit alors trois ou quatre courriels d'excuse la même semaine de sociétés qu'il ne peut pas relier entre elles.

### Les données de mineurs en particulier

Les données de mineurs pèsent autrement, car le mésusage apparaît des années plus tard. Un enfant ne surveille pas un relevé, ne lit pas un rapport de crédit et ne remarque pas que son nom a servi à ouvrir un compte. Le dommage apparaît quand il demande un prêt ou une ligne téléphonique et trouve une trace qu'il n'a pas créée. C'est pourquoi la ligne la plus discrète du courriel, celle qui dit que la date de naissance n'a pas été touchée, méritait une explication plus longue qu'une clause.

### Divulgation sans chiffres

HyperJar a dit ce qu'elle savait : quels champs étaient concernés, lesquels n'ont pas été touchés et quels services elle a rétablis. Les virements et les paiements par puce et code sont revenus ; les achats en ligne restaient suspendus à l'heure d'écrire. Mais elle n'a pas dit combien de clients, quel processeur, ni comment l'attaquant est entré. Dans un incident portant sur des données d'enfants, le silence sur le nombre n'est pas un détail administratif.

Le calendrier a été bon selon le standard habituel : deux jours entre l'information du processeur à HyperJar et celle de l'entreprise aux clients. Mais la vitesse n'a pas été entièrement le choix d'HyperJar ; elle a été fixée par le processeur qui l'a informée. Dans ce modèle, un client sait ce que sait le dernier maillon de la chaîne, et c'est une raison de plus d'insister sur les trois questions sans réponse.

Pour les consommateurs, trois gestes pratiques : traiter comme hostile tout message demandant des données de carte ou un code, surveiller le relevé dans les semaines à venir et remplacer la carte si elle est enregistrée chez des marchands en ligne. Pour les entreprises, la question que cette semaine impose est : qui détient les données de nos clients en notre nom, sous quel contrat, et quel avis nous parvient si cette partie est compromise ?

La question plus difficile est structurelle. Un service de paiement servant des centaines de marchands transforme un incident unique en événement de secteur. Tant que les règles de divulgation n'atteindront pas un niveau permettant à un client de savoir qui détient sa carte, les lettres continueront d'arriver tard, et avec le moins de chiffres possible.

Ailleurs sur ce site : les réservations de Frontier sur le serveur de l'attaquant, la faille de Pizza Hut Japon et la faille de CDS Superstores.
