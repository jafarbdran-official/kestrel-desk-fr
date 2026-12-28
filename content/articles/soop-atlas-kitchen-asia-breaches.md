---
title: "Deux fuites en Asie : SOOP signale 668 membres exposés par injection SQL et Atlas Kitchen alerte ses clients à Singapour"
date: "2026-12-10"
category: "Fuites de données"
slug: "soop-atlas-kitchen-asia-breaches"
summary: "Deux plateformes asiatiques ont révélé cette semaine des fuites de données d'utilisateurs : la plateforme sud-coréenne de diffusion en direct SOOP et la plateforme singapourienne de gestion de restaurants Atlas Kitchen."
cover: "/assets/covers/soop-atlas-kitchen-asia-breaches.webp"
tags: ["Technologie", "Fuites de données"]
---

Deux plateformes asiatiques ont révélé cette semaine des fuites de données d'utilisateurs : la plateforme sud-coréenne de diffusion en direct SOOP et la plateforme singapourienne de gestion de restaurants Atlas Kitchen. Les deux sont plus petites que les incidents des dernières semaines, mais elles partagent une leçon : des données de commande et de compte, même sans carte ni mot de passe, suffisent à construire un message frauduleux crédible. Tout ce qui suit est attribué aux sources citées à la fin, et chaque incident est rapporté tel que l'entreprise l'a décrit.

### SOOP : une faille dans la fonction partenaires

SOOP, anciennement AfreecaTV, a indiqué le mercredi 9 décembre qu'un attaquant extérieur s'est introduit dans sa base de données via une faille d'injection SQL dans la gestion des partenaires de Soop Store, son service de produits dérivés. Selon Chosunbiz, 668 membres ont été touchés. Aju Press indique que l'attaquant est entré vers 8 h le dimanche 6 décembre, et Chosunbiz donne la même date. L'entreprise dit avoir découvert la fuite vers 15 h le même jour, corrigé la faille, bloqué les adresses IP utilisées et révoqué les jetons volés. Selon Chosunbiz, elle a signalé l'incident à l'agence coréenne pour l'internet et la sécurité quelques minutes après minuit le 7 décembre et a écrit individuellement aux utilisateurs touchés.

L'injection SQL est une attaque ancienne et connue : l'attaquant insère des commandes de base de données dans un champ qui ne vérifie pas sa saisie, et la base les exécute comme si elles étaient légitimes.

Selon les deux journaux, les données volées comprenaient des identifiants d'utilisateur, quelques historiques de points et d'utilisation, des historiques de commandes de la boutique et des montants de paiement, ainsi que des jetons d'authentification reliant le compte à des services externes. L'entreprise affirme qu'elles ne comprenaient ni numéros d'identité, ni données de paiement comme les numéros de carte et de compte bancaire, ni adresses de livraison, ni coordonnées, ni mots de passe. Chosunbiz ajoute que les adresses e-mail n'étaient pas concernées non plus, tandis qu'Aju Press mentionne des coordonnées sans nommer explicitement l'e-mail.

L'élément qui mérite le plus d'attention, ce sont les jetons de liaison. Selon leur type et leurs permissions, ces jetons peuvent permettre d'entrer dans un autre service sans mot de passe. Je n'ai rien trouvé dans les deux sources sur le type de ces jetons ni sur les services auxquels ils se connectent, et l'entreprise dit les avoir révoqués. Rien n'indique que quelqu'un les ait utilisés avant la révocation.

### Atlas Kitchen : noms, e-mails et détails de commandes

Selon CNA, Atlas Kitchen, une plateforme qui affirme sur son site que des centaines de marques de restauration l'utilisent, a informé le 9 décembre les clients d'au moins quatre établissements de Singapour (Khao, Jett Barbecue, Epikebabs et Dame Museum Cafe) qu'un tiers non autorisé a accédé à leurs données et/ou les a copiées lors d'une attaque contre ses systèmes entre le 27 et le 28 novembre. Elle dit avoir appris peu avant minuit le 2 décembre que des informations de clients pouvaient avoir été prises, avoir fermé la voie d'accès et renforcé la sécurité. L'ampleur exacte, dont le nombre d'établissements et de clients touchés, reste floue, et CNA a contacté l'entreprise.

Les données comprenaient les noms des clients, leurs adresses e-mail, le fait qu'ils aient commandé en tant qu'invités, et des détails de commande comme les dates, heures, contenus, montants, notes et remises, ainsi que les pourboires, les remboursements et les libellés du moyen de paiement comme la marque de carte. L'entreprise indique que les notes de commande, comme les exigences alimentaires, ont pu aussi être prises. Son message aux clients de Khao précise que les données sensibles comme les adresses, numéros de carte, coordonnées bancaires et mots de passe n'ont pas été touchées, et que les commandes à venir non plus. Jett Barbecue a indiqué dans un message WhatsApp que des noms, numéros de téléphone, e-mails et détails de commandes avaient été consultés, et qu'il avait déposé plainte et saisi la Personal Data Protection Commission. Les deux messages diffèrent sur les numéros de téléphone : celui d'Atlas, tel que CNA le rapporte, ne les mentionne pas, celui de Jett si.

### Des arnaques avec de vraies données

Jett Barbecue dit avoir reçu des signalements de messages WhatsApp frauduleux demandant aux clients de verser un acompte de 200 euros et menaçant d'annuler leur commande à défaut, envoyés depuis un numéro originaire d'Inde. Il indique que ces messages utilisaient des données obtenues le 27 novembre, prévient que d'autres pourraient suivre et que certains clients ont aussi reçu des e-mails d'inscription et d'autres messages WhatsApp. Atlas Kitchen dit avoir reçu des signalements d'escrocs se faisant passer pour des établissements avec de vrais détails de commandes. Elle conseille aux clients de vérifier toute demande de paiement directement auprès de l'établissement via les coordonnées de son site officiel ou de la confirmation de commande d'origine, et de ne pas cliquer sur des liens, ne pas payer et ne pas utiliser de numéros fournis dans un message suspect. Toute personne ayant déjà payé ou partagé des données de carte devrait contacter immédiatement sa banque et porter plainte.

CNA note que l'incident intervient après une série de fuites à Singapour ces dernières semaines, dont celle décrite le 3 décembre par l'Autorité monétaire de Singapour concernant un accès non autorisé à des informations clients via UOB Kay Hian et Azalea Investment Management, et environ 140 000 dossiers de titulaires de permis de travail compromis chez Fullerton Health en novembre.

### Mon avis

Ceci est mon opinion personnelle. Dans les deux cas, ce qui n'a pas été volé compte plus que ce qui l'a été : ni carte, ni mot de passe, et pourtant l'arnaque a déjà commencé à Singapour. Quelqu'un qui connaît votre nom, ce que vous avez commandé et combien vous avez payé peut vous contacter en se faisant passer pour le restaurant. Pour SOOP, ce qui m'intéresse, ce sont les jetons, et j'attends un élément montrant qu'ils n'ont pas été utilisés. Mon conseil général à quiconque reçoit un message au sujet d'une commande : ne payez pas via un lien contenu dans un message, demandez au restaurant sur un numéro que vous connaissez, et ne concluez pas de l'absence de cartes dans la fuite que vous êtes à l'abri d'une fraude.

Traduction automatique de l'original arabe ; non révisée par un rédacteur humain. L'édition arabe fait référence.
