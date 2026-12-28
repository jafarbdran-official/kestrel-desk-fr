---
title: "Alberta : 350 000 personnes dans des systèmes de test, et des numéros qui ne se changent pas"
date: "2026-12-27"
category: "Fuites de données"
slug: "alberta-test-systems-breach"
summary: "Le gouvernement de la province canadienne d'Alberta indique qu'un incident de sécurité lui a été signalé le 12 décembre, qu'une enquête a confirmé que quelqu'un est entré sans autorisation dans des systèmes gouvernementaux, a volé des informations et en a publié une partie en ligne, et que ce qui a pu être exposé comprend des noms, dates de naissance, adresses, numéros de carte santé de l'Alberta et numéros…"
cover: "/assets/covers/alberta-test-systems-breach.webp"
tags: ["Technologie", "Fuites de données"]
---

Le détail qui distingue cet incident des autres de ce mois est le type de système dans lequel les attaquants sont entrés. Selon CBC le 22 décembre, la cible était les systèmes de développement et de test du gouvernement, qui contiennent un mélange de données réelles et fictives. Le gouvernement dit que les pirates ont atteint 500 gigaoctets de données.

Cette phrase mérite une lecture lente, car elle décrit une erreur courante et non un accident. Un environnement de test est construit pour faire tourner les systèmes avant leur mise en service, et le développeur a besoin de données réalistes pour tester, il prend donc une copie de la production. La copie reste, se duplique sur des serveurs moins surveillés, où la journalisation, la supervision et les correctifs sont plus légers, parce que « ce n'est pas la production ». Puis il apparaît que la copie contient de vrais numéros de carte santé et d'assurance sociale, que sa protection est plus mince et que personne ne la regardait.

Qui est réellement exposé ? Pas seulement ceux qui figurent sur la liste. Les numéros de carte santé et d'assurance sociale au Canada ne sont pas des mots de passe et ne changent pas quand ils sont volés. Celui qui a perdu le sien passe des années à expliquer pourquoi il doit vérifier son identité deux fois, pourquoi un guichetier n'ouvre pas un dossier, pourquoi une alerte apparaît à chaque tentative d'ouverture de compte. Le dommage ne tombe pas le jour de la fuite, il tombe chaque fois qu'on lui demande de prouver qu'il est bien lui.

Il existe une seconde couche d'exposition : ceux qui travaillent sur ces systèmes. Les équipes qui construisent des environnements de test sont mesurées sur les dates de livraison, pas sur le nombre de champs réels laissés dans une base. Celui qui valide la production ne valide pas l'environnement de test. C'est pourquoi la question « qui a autorisé des données réelles ici » n'a pas de propriétaire dans la plupart des organisations, et c'est pourquoi cela dure.

La décision dont un responsable technique ou de la protection des données a besoin commence par trois questions posables aujourd'hui. Première : combien de copies des données de production existent hors production, où sont-elles et qui peut y accéder. Deuxième : utilisons-nous des techniques qui gardent les données utilisables pour tester sans les garder réelles, comme la génération synthétique, le masquage ou le chiffrement, devenues pratiques et non théoriques. Troisième : l'environnement de test est-il couvert par la supervision, les alertes et les correctifs comme la production, ou est-il une exception permanente.

Une quatrième décision concerne la notification, et c'est là que le cas canadien montre son vrai visage. The Globe and Mail a rapporté le 23 décembre que les personnes touchées ne seront prévenues qu'à la nouvelle année, environ trois semaines après la découverte de l'incident. Il peut y avoir une raison procédurale légitime, comme la nécessité d'identifier précisément les noms et d'éviter d'avertir ceux qui ne sont pas touchés. Mais l'écart temporel dans ces incidents fait la différence entre un citoyen préparé à un appel suspect et un citoyen qui y répond.

Le contexte qui rend cet incident moins atypique qu'il n'y paraît : une analyse citée par CBC du cabinet d'intelligence de données S2W a trouvé que 5 984 organisations ont vu des infections par rançongiciel publiées sur des sites de fuite au premier semestre 2026, soit 1 555 de plus qu'au premier semestre 2025, avec 44 nouveaux groupes sur la même période. Le groupe qui a revendiqué l'attaque d'Alberta, nommé Azur, n'avait aucun profil public avant ce mois, a revendiqué d'autres attaques sur la même période et se décrit comme un collectif mû uniquement par l'intérêt financier et indifférent à la publicité.

Cette description mérite une pause, car elle change l'attente. Un groupe qui ne veut pas de publicité veut un paiement et n'a pas besoin de tout publier pour prouver son sérieux. Ce qui signifie que le pire résultat n'est pas ce qui a été publié, mais ce qui ne l'a pas encore été.

Et il faut dire ce que les sources officielles ne disent pas : aucun détail sur le mode d'entrée, rien sur la durée de présence des attaquants et aucune ventilation entre ceux dont les données ont été publiées et ceux qui pourraient être touchés. Le gouvernement dit que les chiffres peuvent changer, ce qui signifie que le chiffre actuel est une estimation, pas un décompte.

Une question simple que toute organisation peut se poser ce soir : si quelqu'un entrait dans nos systèmes de test, que trouverait-il ? Dans la plupart des organisations, personne ne connaît la réponse, et c'est là le problème.

La leçon au-delà de l'Alberta : le pire endroit pour des données réelles est celui que personne ne surveille parce que « ce n'est pas la production ». Et les données qui ne se changent pas, comme les numéros d'assurance, méritent d'être tenues hors des environnements de test par décision, non par conseil.
