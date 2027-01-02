---
title: "Une fausse page de réservation d’invité : comment les think tanks sont visés dans la langue des invitations de presse"
date: "2026-12-18"
category: "Sécurité des entreprises"
sections: ["Cyberguerre"]
slug: "une-fausse-page-de-reservation-d-invite-comment-les"
summary: "Le 17 décembre, la société de cybersécurité Iru a publié un rapport sur une campagne d'espionnage qu'elle attribue avec une confiance modérée à un groupe lié au gouvernement iranien, visant des chercheurs et d'anciens responsables via des sites ressemblant à CBS News et à l'Atlantic Council, dont de faux formulaires de réservation d'invité et d'inscription à des réunions."
cover: "/assets/covers/une-fausse-page-de-reservation-d-invite-comment-les.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

Le 17 décembre, la société de cybersécurité Iru a publié un rapport sur une campagne d'espionnage qu'elle attribue avec une confiance modérée à un groupe lié au gouvernement iranien, visant des chercheurs et d'anciens responsables via des sites ressemblant à CBS News et à l'Atlantic Council, dont de faux formulaires de réservation d'invité et d'inscription à des réunions. Le rapport, relayé par CyberScoop et DFIR Wire, décrit une campagne que la société appelle RandApp et qui a livré une porte dérobée nommée DotNetAgent, avec des dates de livraison remontant à juillet.

Ce qui mérite l'attention n'est pas le logiciel malveillant mais l'appât. Un chercheur d'un think tank, ou un ancien responsable qui passe à la télévision, est invité régulièrement à commenter dans les médias. En temps de guerre, les rédactions et les centres de politique cherchent des experts de l'Iran, donc les invitations réelles arrivent souvent. Parmi elles arrive celle d'un site qui ressemble à CBS News et demande au destinataire de remplir un formulaire de réservation d'invité. Rien dans sa forme ne diffère des invitations qu'il reçoit chaque semaine.

Selon le rapport, la campagne a construit des pages imitant CBS News et l'Atlantic Council, puis a utilisé la première pour héberger un faux formulaire d'invitation d'invité. Le chercheur d'Iru Cristian Molina a écrit que la société estime « avec une haute confiance que la campagne a été construite pour atteindre des fellows de think tanks, d'anciens responsables et des experts extérieurs que les médias sollicitent pour un commentaire », et que les deux appâts portaient sur des invitations d'invités. CBS News, l'Atlantic Council et la RAND Corporation ont confirmé n'avoir aucun lien avec la campagne, selon la société.

Le nom RandApp vient d'un fichier que les faux sites servent aux Mac. Ce n'est pas un hasard : les chercheurs et les fellows de politique utilisent beaucoup les Mac, et les logiciels de surveillance sur macOS sont moins courants que sur Windows, l'attente de risque de la cible est donc plus faible.

### La chronologie : l'infrastructure suit le calendrier de la guerre

La partie la plus importante du rapport, ce sont ses dates. L'enregistrement des domaines de la campagne a commencé le 17 février, peu avant le début des frappes américano-israéliennes sur l'Iran, et s'est poursuivi jusqu'à fin juillet. Une activité supplémentaire est apparue le 20 mai, alors qu'un blocus naval américain des ports iraniens et un cessez-le-feu étaient tous deux en vigueur. VirusTotal a vu une compilation RandApp pour la première fois le 5 juillet, trois jours avant l'effondrement du cessez-le-feu. Molina a écrit que « l'infrastructure de la campagne suit le calendrier de la guerre ».

Cette phrase est l'analyse. Une campagne criminelle ordinaire choisit ses cibles par l'argent ; une campagne d'espionnage liée à un service de renseignement les choisit selon le besoin de ce service à un moment politique donné. Enregistrer des domaines avant les frappes implique une préparation, et construire en juillet implique que quelqu'un voulait accéder à des experts au moment où leur opinion devenait précieuse. Le schéma ne prouve pas qui est derrière, mais il explique pourquoi cela mérite plus de sérieux qu'un incident de phishing ordinaire.

### Pourquoi « collez cette commande » est pire que « cliquez sur ce lien »

La technique utilisée ici est connue sous le nom de ClickFix, ou « coller pour réparer ». La page de réservation d'invité ne demande pas de mot de passe. Elle demande quelque chose qui paraît technique et nécessaire : ouvrir Terminal, ou la boîte Exécuter de Windows, et coller la commande suivante pour confirmer la réservation ou activer la réunion. Ensuite, la commande télécharge la porte dérobée et l'exécute avec les privilèges de l'utilisateur lui-même.

Cette méthode contourne une bonne part de la protection bâtie autour des liens : aucun fichier n'est téléchargé d'un clic, aucun avertissement du navigateur n'apparaît, aucune pièce jointe n'est analysée. La commande paraît à l'utilisateur une étape technique légitime, et c'est pourquoi elle marche. Le conseil d'Iru est explicite : les équipes de sécurité des think tanks, des organisations de politique et des médias travaillant sur la politique iranienne devraient traiter comme malveillante toute page de réunion ou de réservation d'invité qui demande de coller une commande dans Terminal ou Exécuter.

La campagne telle que décrite vise un environnement anglophone, mais le modèle se copie directement en arabe. Les centres de recherche à Beyrouth, Amman, Doha et au Caire, les journalistes couvrant l'Iran et la région, et les anciens responsables qui passent à la télévision reçoivent tous des invitations à des entretiens et des formulaires d'inscription. Ce qui les sépare de la cible américaine, c'est la langue, pas la logique.

Dans cette région s'ajoute une couche : beaucoup de ces institutions travaillent avec de petits budgets, sans équipe de sécurité dédiée, avec des appareils partagés et des chercheurs qui utilisent des comptes personnels pour le travail. Cela rend l'appât plus efficace, car celui qui reçoit l'invitation est aussi celui qui décide si le lien est sûr.

Quatre mesures valent pour un petit centre de recherche comme pour une grande institution. D'abord une règle écrite : toute invitation d'invité ou de réunion se vérifie par un canal connu d'avance, pas par le lien lui-même, le numéro de la coordination, le site officiel, une adresse mail connue. Ensuite l'interdiction de coller des commandes comme politique, et une formation des chercheurs : toute page qui demande une commande dans le terminal est une attaque. Puis la séparation des appareils de travail sensible de la navigation quotidienne, et une protection sur Mac comme sur Windows. Enfin la surveillance des domaines suspects portant des noms de médias et de think tanks, car leur enregistrement des semaines à l'avance est ce qui rend l'appât possible.

Ici aucun serveur n'a été compromis et aucun vol massif de mots de passe n'a eu lieu ; le métier de la victime a servi d'arme. Qui a l'habitude d'être invité à commenter ne trouvera pas une invitation de plus étrange. La défense dans ce type d'attaque ne vient pas d'un pare-feu mais d'une habitude : vérifier par un canal connu avant tout clic ou collage. Qui croit que le danger commence à la vue d'un fichier bizarre doit savoir qu'aujourd'hui il commence à la vue d'une invitation qui paraît ordinaire.

Ailleurs sur ce site : la Protection Avancée de Google, les caméras Apple Home et le Galaxy S26 Defence.

Aussi en arabe : النسخة العربية · et en anglais : English version.
