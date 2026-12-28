---
title: "Aucun hôtel n'a été piraté : 629 établissements et 210 entreprises dans une seule faille chez un fournisseur de formulaires de réservation"
date: "2026-12-25"
category: "Fuites de données"
slug: "aucun-hotel-na-ete-pirate-629"
summary: "L'entreprise japonaise Activalues, qui exploite les formulaires de réservation et de demande utilisés par les hôtels, a annoncé le 8 décembre et mis à jour son avis le 23 décembre qu'un accès non autorisé avait été confirmé le 5 décembre sur une fonction affichant les résultats des demandes dans son service talkappi, et que l'impact atteignait 210 entreprises et 629 établissements, selon lainyzine le 25 décembre et…"
cover: "/assets/covers/aucun-hotel-na-ete-pirate-629.webp"
tags: ["Technologie", "Fuites de données"]
---

L'entreprise japonaise Activalues, qui exploite les formulaires de réservation et de demande utilisés par les hôtels, a annoncé le 8 décembre et mis à jour son avis le 23 décembre qu'un accès non autorisé avait été confirmé le 5 décembre sur une fonction affichant les résultats des demandes dans son service talkappi, et que l'impact atteignait 210 entreprises et 629 établissements, selon lainyzine le 25 décembre et l'avis officiel de Toyoko Inn du 17 décembre. L'entreprise a indiqué qu'aucune intrusion dans le serveur ni accès au panneau d'administration ou à ses autres services n'avait été confirmé, et que la faille permettant l'affichage des données de demande avait été corrigée.

Les informations qui ont pu être exposées sont ce qu'un client saisit dans le formulaire : nom, téléphone, adresse électronique, adresse postale et le reste des réponses, et certains établissements ont ajouté des champs sensibles, JR West Hotels indiquant qu'un identifiant de membre et l'identifiant d'une carte de transport enregistrée sur cette adhésion pouvaient figurer parmi elles, et Kyoritsu Maintenance que des informations sur les allergies alimentaires pouvaient en faire partie. Certains établissements ont publié des chiffres partiels : 16 766 cas chez Kyoritsu, 1 303 au Tokyo Dome Hotel, 489 dans trois hôtels Miyako et jusqu'à 67 916 chez Orix dans 15 établissements, d'autres n'ayant publié aucun chiffre. Activalues a indiqué qu'au 23 décembre elle n'avait pas confirmé qu'un tiers ait obtenu ou stocké les informations mais ne pouvait exclure une fuite, qu'elle avait déposé un rapport préliminaire auprès de la Commission de protection des informations personnelles le 7 décembre, et qu'elle avait désactivé les liens concernés, renforcé la séparation des données et ajouté un blocage automatique.

L'idée qui mérite une pause, c'est que le client n'a pas choisi ce fournisseur et ne connaît pas son nom, et s'est pourtant trouvé exposé à cause de lui. La question que tout client se pose est la mauvaise : ai-je séjourné dans un hôtel qui a été piraté ? La bonne question : ai-je utilisé un formulaire géré par un fournisseur partagé par des centaines d'hôtels ? La différence est celle entre un incident et une chaîne d'approvisionnement.

La condition technique est ici concrète et précise : la faille n'était ni dans le serveur ni dans le réseau mais dans une fonction affichant les résultats des demandes, donc dans la logique d'autorisation à l'intérieur de l'application. L'erreur courante qui produit ce type d'incident est une application qui affiche un enregistrement selon un identifiant transmis par l'utilisateur au lieu de vérifier d'abord que l'enregistrement lui appartient. L'attaquant n'a besoin ni de mot de passe ni de logiciel malveillant, seulement de changer un numéro dans la requête et de voir l'enregistrement d'un autre.

Qui est réellement exposé ? Le client qui a utilisé l'un des formulaires sur la période indiquée, et ce qui compte le plus n'est pas son nom mais le contenu de ses réponses : une allergie alimentaire, un besoin particulier, un numéro de carte de transport enregistré sur une adhésion ou une adresse. Ce ne sont pas des données marketing mais des détails utilisés dans un message crédible : nous sommes l'hôtel, nous devons confirmer votre réservation. Qui se croit exposé sans l'être ? Celui qui a réservé directement dans un hôtel qui n'utilise pas ce fournisseur, ou qui a payé en espèces à l'arrivée et n'a jamais rempli de formulaire en ligne : l'incident est dans les formulaires, pas dans tout le système de réservation.

Un détail des avis mérite attention : les périodes diffèrent entre établissements, certaines commençant en avril 2026 et d'autres en juillet 2023. Cela signifie que les données accumulées dans le formulaire n'ont pas été nettoyées après la fin de l'usage et sont restées affichables pendant des années. La leçon dépasse l'incident : un formulaire qui recueille des réponses libres devient une archive s'il n'est pas supprimé, et une archive grandit et devient plus dangereuse avec l'âge.

La décision qu'un responsable d'un groupe hôtelier ou d'une société d'exploitation devrait prendre tient en quatre points. Premièrement, inventorier les fournisseurs par lesquels passent les données des clients : la question n'est pas combien de fournisseurs nous traitons mais quel fournisseur voit réellement les données. Deuxièmement, réduire les champs dans chaque formulaire, car chaque champ libre est un endroit où le client saisit ce que vous ne vouliez pas : une allergie, un numéro de carte, une adresse. Troisièmement, tester l'autorisation au niveau de l'enregistrement et non de la page, en confirmant qu'un utilisateur ne peut pas voir l'enregistrement d'un autre en changeant un identifiant. Quatrièmement, supprimer les réponses après la fin de l'usage, car des données que vous ne gardez pas ne peuvent pas fuir.

Pour le client, une décision simple : ne saisissez pas dans un formulaire hôtelier ce que votre séjour n'exige pas, ne mettez pas de numéro de carte ni de photo de document dans un champ de notes, et considérez-le comme exposé dès l'envoi. Un message vous demandant de confirmer vos données après cet incident se traite en appelant l'hôtel au numéro de son site officiel, non en répondant.

Un point sur la divulgation demeure : l'entreprise a déclaré ne pas avoir confirmé qu'un tiers ait obtenu les données, ce qui est vrai et en même temps limité, car l'absence de preuve de la prise n'est pas la preuve de l'absence de prise, et un incident annoncé ainsi laisse le client en attente. Annoncer de cette façon est juridiquement correct, mais l'honnêteté exige de dire au client quoi faire maintenant, pas seulement ce qui n'est pas confirmé.

Ce que nous ne savons pas : si quelqu'un a réellement lu les données, combien de clients ont été touchés au total, si les autres hôtels publieront leurs chiffres, et qui est entré et pourquoi. Le plus important : si la faille existait bien avant le 5 décembre, car les périodes indiquées renvoient à des données anciennes qui étaient affichables.

### Articles liés

Japon : un portail de consultation de l'épargne retraite contenait des numéros de compte et 850 codes, et le petit nombre est le grand risque

Maroc : l'arrestation de l'opérateur de Kazu ne rend pas les données de 100 000 patients, et c'est la leçon

Émirats : le délai des SMS s'achève le 31 décembre, et l'usurpateur du nom d'expéditeur passait par un intermédiaire, pas par le réseau
