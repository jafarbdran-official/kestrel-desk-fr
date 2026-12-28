---
title: "Pulmuone annonce 570 000 personnes touchées deux jours après Lotte On : un code d'entrée d'immeuble n'est pas une donnée, c'est un secret qui ne devrait jamais être stocké"
date: "2026-12-12"
category: "Fuites de données"
slug: "pulmuone-570000-touches-code-immeuble"
summary: "L'entreprise agroalimentaire coréenne Pulmuone a indiqué que les données d'environ 570 000 personnes pourraient avoir été exposées, dont 162 000 clients enregistrés, 14 000 personnes ayant reçu des cadeaux via son service de cadeaux et 393 000 membres dormants. Un intrus extérieur aurait atteint son système vers 20 h 32 le 9 décembre et consulté des données clients sans autorisation, selon SBS et le Financial News."
cover: "/assets/covers/pulmuone-570000-touches-code-immeuble.webp"
tags: ["Technologie", "Fuites de données"]
---

La liste publiée par l'entreprise couvre neuf types de données : identifiants d'utilisateur, mots de passe chiffrés, noms, numéros de téléphone, adresses électroniques, dates de naissance, sexe, adresses et codes d'entrée d'immeuble partagés. Pulmuone a annoncé l'incident dans un avis signé du directeur général Lee Woo-bong sur le site de Shop Pulmuone et a envoyé des messages texte individuels, précisant avoir listé tous les champs susceptibles d'avoir été exposés car elle ne peut déterminer exactement ce qui a fuité pour chaque client.

C'est le deuxième incident de ce type en trois jours. Deux jours plus tôt, Lotte On signalait une fuite touchant 7,14 millions de membres, et le même champ, le mot de passe d'entrée partagé, figurait sur cette liste. La présence du même champ chez deux grandes entreprises n'est pas une coïncidence mais le signe d'une pratique courante du commerce en ligne coréen : le code de la porte de l'immeuble est demandé pour faciliter la livraison, afin que le livreur puisse ouvrir l'entrée et monter le colis jusqu'à la porte au lieu de le laisser dans la rue.

La question technique devant laquelle il faut s'arrêter : pourquoi les mots de passe sont-ils stockés « chiffrés » alors que le code d'entrée est stocké en clair ? La réponse est que l'entreprise sait protéger un secret qu'elle n'a jamais besoin de lire, et stocke donc le mot de passe sous une forme non réversible. Le code d'entrée est inutile si le livreur ne peut pas le lire : il doit donc être stocké sous une forme lisible, ce qui transforme chaque sauvegarde et chaque fuite en divulgation directe d'un secret physique.

C'est le point central : certaines données ne se protègent qu'en ne les collectant pas. Le code d'entrée peut être chiffré, mais chiffrer signifie qu'une clé existe quelque part, et qui atteint le système et sa clé lit le code comme le livreur. Il peut être haché, mais le hachage empêche la lecture et détruit donc sa fonction. Le champ lui-même est le défaut, pas la manière de le stocker.

Cela rend la décision de gestion claire et plus difficile qu'elle n'y paraît : les plateformes doivent repenser le parcours de livraison pour ne plus avoir besoin du tout du code d'entrée, par une livraison au portail, un appel à l'arrivée, des consignes à colis ou un code temporaire à usage unique que le client émet pour un envoi précis au lieu d'un code permanent appartenant à tout l'immeuble. Tout compromis qui accepte de stocker le code permanent dans la base de la plateforme reproduit le même problème.

Qui est réellement exposé compte ici. D'abord le titulaire du compte : nom, téléphone, adresse, peut-être courriel. Le second groupe, plus large, est tous ceux qui vivent dans le même immeuble, car un code d'entrée partagé n'appartient pas à la personne qui a commandé. Une entreprise qui a collecté le code « pour faciliter la livraison » a réparti le risque sur des gens qui ne se sont jamais inscrits chez elle et n'ont rien accepté, et ce dommage n'apparaît pas dans le décompte des personnes touchées auxquelles l'entreprise envoie des messages.

L'ampleur du problème apparaît dans un petit détail de l'annonce : l'entreprise dit avoir listé tous les champs possibles parce qu'elle ne peut déterminer ce qui a fuité pour chaque client. Cela signifie qu'elle conserve des journaux qui ne lui permettent pas de savoir ce qui a réellement été lu, une faiblesse de journalisation non moins importante que la fuite. Une organisation qui sait ce qu'elle stocke mais pas qui a lu quoi ne peut pas dire aux gens contre quoi se protéger : elle leur remet une liste complète à gérer.

Le dommage pratique ne s'arrête pas au vol direct. Qui détient une adresse de domicile et le code d'entrée sait comment atteindre la porte de l'appartement, et sait quand un colis est en route si les données de commande sont aussi exposées. Avec le nom et le téléphone du résident, un appel convaincant à la porte ou au téléphone peut être construit. C'est ce qui rend ces données plus dangereuses qu'une adresse électronique volée, même si la première ressemble à « une petite donnée » et la seconde à « une donnée sensible ».

Ce que l'on doit exiger du régulateur coréen, après deux incidents identiques en trois jours, ce ne sont pas des campagnes de sensibilisation ni une amende à une entreprise, mais une règle claire : un code d'entrée partagé n'est pas une donnée personnelle que l'on collecte avec consentement, c'est un secret physique appartenant à un groupe de résidents et il ne devrait pas être stocké dans les systèmes de commerce en ligne. De telles règles existent déjà dans d'autres domaines où des secrets d'accès physique sont en jeu, et rien ne justifie d'en exempter les achats.

Pour une personne touchée, les premiers pas sont pratiques : changer le code de l'immeuble si possible, prévenir la gestion si ce n'est pas le cas, changer le mot de passe du compte d'achat et de tout autre compte utilisant le même, surveiller toute expédition ou demande de remboursement à son nom et se méfier des messages citant les détails de sa commande et demandant de confirmer des données. Surtout, elle devrait savoir que le champ « code d'entrée » de son profil est à supprimer, et pas seulement à mettre à jour.

Traduction automatique de l'original ; non relue par un rédacteur humain. L'édition en arabe est la version de référence.
