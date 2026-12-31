---
title: "ZeroTier : un zero-day dans une ancienne plateforme aurait pu mettre les clés réseau des clients entre les mains d'un attaquant"
date: "2026-12-31T23:06:16+03:00"
category: "ثغرات وبرمجيات"
slug: "zerotier-controller-keys-breach-recreate-networks"
summary: "ZeroTier, fournisseur de réseaux virtuels, a indiqué avoir détecté le 21 décembre un accès non autorisé à ses systèmes, que les conclusions préliminaires situent l'accès entre le 18 et le 22 décembre et qu'il a concerné son réseau interne, ses bases de données et des données de f"
cover: "/assets/covers/zerotier-controller-keys-breach-recreate-networks.webp"
tags: ["ZeroTier", "réseaux virtuels", "clés de contrôleur", "zero-day", "accès non autorisé", "infrastructure", "double facteur"]
---

ZeroTier, fournisseur de réseaux virtuels, a indiqué avoir détecté le 21 décembre un accès non autorisé à ses systèmes, que les conclusions préliminaires situent l'accès entre le 18 et le 22 décembre et qu'il a concerné son réseau interne, ses bases de données et des données de facturation limitées, ainsi que peut-être des dépôts de code. Dans sa mise à jour du 26 décembre, l'entreprise précise que l'analyse initiale de la cause pointe une vulnérabilité zero-day jusqu'alors inconnue dans la base de code de Legacy Central, désormais corrigée.

L'entreprise ajoute avoir fait tourner tous les identifiants et clés de sécurité, déployé de nouveaux serveurs, renforcé la surveillance et travailler avec des experts forensiques externes et les autorités. The Hacker News a rapporté les détails le 31 décembre, SC Media et CyberInsider les 28 et 25 décembre.

La phrase la plus importante du communiqué est celle qui porte sur les clés. L'entreprise dit avoir établi que l'attaquant « aurait pu accéder » aux clés des contrôleurs hébergés chez ZeroTier, qu'elle ne peut confirmer si elles ont été consultées, qu'elle n'en a aucune preuve et qu'elle surveille les indicateurs. Cette formulation se lit lentement : ce n'est ni un démenti ni une confirmation, mais l'aveu que la clé était à portée.

Pourquoi cette clé compte-t-elle autant ? Dans un réseau ZeroTier, le contrôleur est l'autorité qui décide quel appareil est admis. Détenir la clé du contrôleur permet de modifier la configuration du réseau d'un client et d'y ajouter un appareil non autorisé. L'attaquant n'a donc pas besoin de franchir le pare-feu du client, seulement d'enrôler un appareil dans un réseau auquel tous les appareils internes font déjà confiance.

C'est pourquoi l'entreprise a demandé aux clients de recréer leurs réseaux et de migrer tous les appareils, de réinitialiser leur configuration à deux facteurs et de s'enrôler à nouveau, et de surveiller les comptes à la recherche d'appareils, d'administrateurs ou de réglages inconnus. La raison technique : l'identifiant d'un réseau ne peut pas être changé, il n'existe aucun moyen de renouveler la clé d'un réseau existant, la seule voie est de créer un nouveau réseau avec les mêmes réglages et d'y déplacer les appareils. L'entreprise a relevé les limites de réseaux pour permettre de faire tourner l'ancien et le nouveau côte à côte pendant la migration.

Les distinctions tracées par l'entreprise comptent aussi, car elles délimitent le dommage. Ses serveurs racines hébergés ne sont pas touchés car gérés séparément. Les contrôleurs auto-hébergés ne sont pas touchés car leurs clés n'ont jamais été détenues par ZeroTier. Le trafic traversant les réseaux est chiffré de bout en bout et illisible pour l'entreprise. Le logiciel et le protocole ZeroTier One ne sont pas touchés : ce n'était pas une attaque de la chaîne d'approvisionnement du code. Ce qui a pu fuir n'est pas le contenu des communications mais l'appartenance au réseau.

C'est la différence que le lecteur doit retenir : dans beaucoup d'incidents le danger est la lecture de données, ici le danger est l'admission d'un nouvel appareil dans un réseau interne. Un appareil admis ne lit pas forcément ce qui traverse le réseau, mais il peut atteindre les services qui font confiance au réseau : panneaux d'administration, serveurs de fichiers, systèmes de caméras, automates industriels, car ces systèmes ne demandent pas qui vous êtes mais de quel réseau vous venez.

La condition technique mérite une pause : la faille n'était ni dans le protocole ni dans le chiffrement, mais dans la base de code « ancienne » d'une plateforme web. La couche qui a mené l'attaquant aux clés était une vieille page ni mise à jour ni retirée, alors que toute l'attention portait sur le produit moderne. Le schéma se répète : les systèmes que « plus personne n'utilise » restent connectés, sortent de l'inventaire et restent l'entrée.

Qui est réellement exposé ? Pas quiconque a utilisé le réseau une fois, mais toute organisation qui dépend de contrôleurs hébergés comme tissu de connectivité permanent : petits bureaux reliant des agences, prestataires gérant les réseaux de nombreux clients, et peut-être des liens entre systèmes d'exploitation ou de surveillance. Se croit à l'abri celui qui dit que son trafic est chiffré, ce qui est vrai, mais oublie que le chiffrement protège le contenu, non l'appartenance.

La décision du défenseur commence par la classification de ce que l'on détient. Si le réseau relie des panneaux d'administration ou des équipements d'exploitation, le contrôleur n'est pas un service administratif mais la clé de tout ce qui est sur le réseau, et doit être traité comme tel. Les étapes pratiques : inventorier réseaux et appareils, créer de nouveaux réseaux et déplacer les appareils plutôt que changer un mot de passe, réenrôler le double facteur, puis examiner les journaux d'appartenance pour repérer des appareils apparus entre le 18 et le 22 décembre et absents aujourd'hui.

Une question plus profonde est à trancher avant le prochain incident : la clé de votre réseau doit-elle être chez quelqu'un d'autre ? L'entreprise dit que les contrôleurs auto-hébergés n'ont pas été touchés car les clés n'étaient jamais chez elle. Cela fait de l'hébergement une décision de sécurité et non de confort, et qui relie des systèmes sensibles via un réseau hébergé accepte que la racine de confiance soit hors de ses murs. C'est acceptable si le choix est conscient ; le risque est de le faire sans le savoir.

La leçon qui revient dans chaque incident de ce type : quand un fournisseur dit qu'il « ne peut pas confirmer » que vos clés ont été volées, la bonne réponse n'est pas d'attendre la confirmation mais d'agir sur la possibilité. Une clé qui peut être ailleurs n'est plus votre clé.
