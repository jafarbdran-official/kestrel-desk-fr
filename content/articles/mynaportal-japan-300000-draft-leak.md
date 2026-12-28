---
title: "Japon : les données de 300 000 personnes fuitent de Mynaportal, et il s'agit surtout de demandes jamais déposées"
date: "2026-12-27"
category: "Fuites de données"
slug: "mynaportal-japan-300000-draft-leak"
summary: "L'Agence numérique du Japon a annoncé le 25 décembre que les données d'environ 300 000 personnes avaient pu fuiter du portail gouvernemental Mynaportal, après un accès non autorisé au système de demandes en ligne et au service guichet unique de création d'entreprises."
cover: "/assets/covers/mynaportal-japan-300000-draft-leak.webp"
tags: ["Technologie", "Fuites de données"]
---

Le détail qui mérite une pause est l'origine des données fuitées. L'agence dit que ce qui a pu fuiter est une partie des données de demandes liées aux services municipaux et à la création d'entreprises, précisément « lorsque la demande a été interrompue sans être achevée ». Autrement dit, des données que leurs titulaires ont saisies puis abandonnées, en fermant la page ou sans franchir la dernière étape, sont restées stockées sur le serveur, et le tiers non autorisé y a accédé.

Les chiffres publiés : environ 300 000 noms et adresses, le numéro d'identité nationale My Number d'environ 9 000 personnes et un numéro de compte bancaire pour environ 11 000, les courriels et téléphones étant encore en cours de comptage. Elle précise que des informations comme le montant du dépôt n'ont pas fuité et que les comptes servant à recevoir des fonds publics n'ont pas été touchés.

Il faut lire ces chiffres en contexte : environ 87 millions de personnes sont inscrites dans le système, selon l'Agence France-Presse citant le ministre de la Transformation numérique Toshiharu Furukawa, les personnes touchées sont donc une petite part d'une base immense. Cela ne réduit pas l'incident, mais montre que le dommage n'est pas dans le volume : il est dans le type de champ, un numéro d'identité nationale et un compte bancaire dans un dossier jamais achevé.

La condition technique n'est pas une vulnérabilité obscure mais une décision de conception. Le système conserve le brouillon de la demande sur le serveur pour que l'utilisateur y revienne, ce qui est en soi un avantage. Le problème est que le brouillon contient des champs sensibles, le numéro d'identité et le numéro de compte, et que sa durée de conservation ne dépend ni de la volonté de son titulaire ni d'un besoin réel. Un attaquant n'a pas besoin de forcer la base centrale si d'anciens chemins ouverts portent les mêmes copies.

Ce qui n'a pas été atteint constitue la partie rassurante du communiqué : le portail lui-même, le système de carte d'assurance maladie et le système d'information fiscale et de retraite n'ont pas été compromis selon l'agence, et la séparation réseau entre le système de demandes et ces systèmes figure sur le schéma publié. Cela signifie que la conception segmentée a limité la propagation, et que ce qui a cédé est la couche frontale et les demandes.

Qui est réellement exposé ? Trois catégories. Le demandeur qui n'a pas terminé : ses données sont stockées à son insu, et il peut ignorer qu'il est touché car, de son point de vue, rien n'a été déposé. Celui qui a terminé : ses données sont dans le système principal, et le risque est moindre tant que la protection y tient. Et la collectivité qui reçoit les demandes : les données ont été recueillies en son nom, et le dommage se voit dans la confiance du public envers ses services, pas seulement dans ses systèmes.

Une étape pratique pour toute personne touchée : les données fuitées ne permettent pas d'extraire des dossiers fiscaux ou de retraite avec le seul numéro d'identité, selon l'agence, mais elles permettent un courriel convaincant usurpant l'agence. L'agence a dit clairement qu'elle ne demande ni mots de passe ni données de carte par courriel ou téléphone, et cette phrase est ce qu'il faut retenir quand un appel demande de « mettre à jour ses données ».

La décision dont un responsable d'un service public numérique a besoin tient en cinq points. Premier : gardons-nous des champs sensibles dans les brouillons de demande, ou les recueillons-nous seulement à la dernière étape, une fois la demande complète, car un champ non stocké ne peut pas fuiter. Deuxième : avons-nous un délai de suppression des brouillons abandonnés, 24 heures ou sept jours, ou restent-ils indéfiniment. Troisième : le chemin frontal est-il isolé des bases sensibles, ou une seule requête suffit-elle pour les atteindre. Quatrième : surveillons-nous les anomalies dans les demandes, car plusieurs erreurs en une journée étaient un signal disponible avant la découverte. Cinquième : notifions-nous les personnes réellement touchées et celles qui ignorent l'être, car la notification inclut quelqu'un qui croit n'avoir jamais rien déposé.

Une dimension concerne la région arabe plus que le Japon : beaucoup de gouvernements arabes ont transféré leurs services vers des portails unifiés ces dernières années, beaucoup de ces portails conservent des brouillons, et beaucoup recueillent le numéro d'identité dès la première étape avant de vérifier si la demande est même éligible. La question que pose Mynaportal est : savons-nous combien de brouillons abandonnés portant des numéros d'identité dorment sur nos serveurs aujourd'hui, et qui peut y accéder.

Et il faut dire ce que le communiqué ne dit pas : l'agence n'a pas expliqué comment l'attaquant est entré, qui il était, ni s'il s'agissait d'une vulnérabilité connue ou d'identifiants volés. Le communiqué cite une enquête en cours et promet des mises à jour, sans chiffre définitif des personnes touchées. Ce qui est établi : les services sont arrêtés depuis le 19 décembre, l'aveu est venu six jours après l'arrêt, et les chiffres publiés sont préliminaires.

La leçon au-delà du Japon : le pire dans une fuite n'est pas ce qui a été volé mais ce qui a été conservé sans raison. Une demande jamais déposée n'est pas un dossier public et ne devrait pas être traitée comme tel.
