---
title: "Quatre des cinq plus grandes banques de Corée : des chiffres petits et une histoire qui ne l’est pas"
date: "2026-12-17"
category: "Sécurité des entreprises"
slug: "quatre-des-cinq-plus-grandes-banques-de-coree-des"
summary: "Woori Bank et Standard Chartered Bank Korea ont signalé jeudi deux failles distinctes. Chez Woori, un système externe servant à traiter les demandes des services affiliés de la banque a été compromis, exposant 14 175 dossiers : 13 437 appartenant à des salariés de la banque et 738 à des personnes ayant demandé ces services."
cover: "/assets/covers/quatre-des-cinq-plus-grandes-banques-de-coree-des.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

Woori Bank et Standard Chartered Bank Korea ont signalé jeudi deux failles distinctes. Chez Woori, un système externe servant à traiter les demandes des services affiliés de la banque a été compromis, exposant 14 175 dossiers : 13 437 appartenant à des salariés de la banque et 738 à des personnes ayant demandé ces services. Les champs étaient noms, identifiants d'utilisateur, téléphones et adresses électroniques, sans numéros d'enregistrement de résident ni données financières, selon la banque.

Chez SC Bank Korea, la banque a détecté dimanche soir des tentatives d'accès inhabituelles sur un service additionnel lié à la banque en ligne. Les données de 236 clients ont été exposées, dont des numéros d'utilisateur de banque en ligne et des numéros de compte de dépôt. La banque a suspendu le service et entamé une revue complète.

### Le petit chiffre est le point

Lus seuls, les deux cas paraissent mineurs : 14 000 et 236, contre 25 000 chez Shinhan en octobre, ou les millions d'autres incidents. Le contexte coréen dit autre chose. La commission des services financiers a rapporté que 37 institutions financières ont enregistré 40 incidents de sécurité entre le 30 septembre et le 3 novembre, avec environ 473 000 dossiers de données personnelles confirmés exposés. Quatre des cinq plus grandes banques du pays ont désormais reconnu un incident. La cinquième, NH NongHyup, est la seule exception.

La vague a commencé il y a deux mois. En octobre, Shinhan a révélé environ 25 000 clients dans un incident soupçonné d'être assisté par IA, tandis que d'autres failles ont touché 2 210 clients chez KB Kookmin et 89 chez Hana. En même temps, les attaquants ont essayé Woori, dont le système de prévention des intrusions les a bloqués. Les reportages nomment aussi la Korea Development Bank, BNK Busan Bank, des assureurs, des sociétés de titres et des émetteurs de cartes. Le tableau n'est pas un grand incident mais une série de petits à la suite.

### Des systèmes latéraux, pas le cœur

L'observation technique importante est que les deux attaques ont frappé des systèmes périphériques : la plateforme de demandes des services affiliés, et un module additionnel dans la banque en ligne. Rien au cœur du système bancaire. Ce n'est pas une consolation ; c'est la description précise d'un schéma. Les systèmes centraux vivent dans des contrôles réglementaires, des tests d'intrusion et une surveillance constante. Les systèmes latéraux sont bâtis pour un usage administratif, parfois portés par une petite équipe ou un prestataire, et détiennent pourtant des droits sur des bases pleines de noms et de téléphones.

Woori a indiqué que les adresses IP utilisées dans l'attaque remontaient à des localisations en Amérique du Sud et en Europe, et que l'IA serait utilisée. La seconde partie demande de la prudence : la banque n'apporte aucune preuve, et la presse coréenne rapporte sa version. Même sans IA, ce qui se passe se décrit mieux comme de l'automatisation : balayage large de systèmes exposés, rejeu d'identifiants volés, exploitation rapide de failles publiées et hameçonnage en coréen écrit avec moins de fautes.

L'attribution est difficile dans ce type d'incident. Les adresses remontent à l'Amérique du Sud et à l'Europe, ce qui peut désigner une infrastructure d'hébergement ou un réseau de relais plutôt que la position de l'attaquant. Des outils partagés entre plusieurs groupes, et des logiciels vendus comme plateformes prêtes à l'emploi, rendent l'empreinte technique moins parlante qu'un lecteur ne l'attendrait. « Assisté par IA » reste donc une description de méthode, pas une preuve d'identité.

### Pourquoi les numéros de compte comptent

Les champs de SC paraissent minces : un numéro d'utilisateur et un numéro de compte. En Corée du Sud, cette combinaison est la matière première de la fraude téléphonique. Un appelant connaît votre nom et votre numéro de compte, évoque une « transaction suspecte » et vous pousse à installer une application ou à déplacer de l'argent vers un « compte sûr ». L'incident ne se termine pas par un export de base. Il se termine par le premier appel passé une semaine plus tard.

Woori affirme qu'aucun client de la banque n'a été touché. C'est vrai au sens étroit, mais 13 437 salariés ne sont pas un chiffre administratif. Ce sont des personnes avec des noms et des coordonnées, et elles peuvent être la cible plus facile précisément parce qu'on les connaît dans le secteur.

Qui profite des données de salariés ? Quelqu'un qui veut avoir l'air interne. Le nom, le téléphone et le courriel d'un salarié suffisent pour un appel qui convainc un collègue que « l'informatique » a besoin d'un code ou d'un mot de passe, ou pour un message à la signature authentique envoyé à une autre personne de la banque. Les 738 demandeurs sont le groupe le plus faible : des personnes qui ont confié leurs données à un petit portail et qui ignorent souvent quel système les détient ni à qui se plaindre.

Il y a aussi un problème d'incitation dans la manière de signaler les failles. Une institution qui annonce un petit incident affronte immédiatement des questions sur ses causes. Une qui se tait n'en affronte aucune. Quand 37 institutions signalent 40 incidents en cinq semaines, l'agrégat devient la vraie histoire, et aucune institution ne produit ce chiffre. C'est pourquoi le décompte du régulateur, et non les communiqués dispersés, mérite d'être suivi.

### Ce qui doit changer

La leçon opérationnelle est claire et coûteuse : inventorier chaque système exposé à internet, y compris les petits services additionnels, attribuer un responsable à chacun, exiger la double authentification partout, et surveiller les données qui sortent et pas seulement le trafic qui entre. Les systèmes bâtis une fois pour un usage administratif sont ceux qui sortent de l'inventaire, et l'un d'eux était la voie d'entrée ici.

La divulgation reste la question ouverte. Un chiffre de 473 000 dossiers dans 37 institutions en cinq semaines signifie qu'un client coréen a reçu des avis dispersés plutôt qu'une image unique. La divulgation agrégée du secteur, produite par le régulateur après coup, est ce qui permet à un client de comprendre l'ampleur de l'exposition au lieu de lire une petite histoire chaque semaine.

Ce qu'un client peut faire maintenant est limité mais pas rien : ne jamais communiquer un code ou un mot de passe au téléphone, appeler la banque au numéro imprimé sur la carte et non à celui affiché à l'écran, et supposer que son nom et son numéro de compte peuvent servir dans un appel convaincant ces prochaines semaines.

Ailleurs sur ce site : les données d'enfants sur cartes prépayées, les réservations de Frontier sur le serveur de l'attaquant et la faille de Goldwin.
