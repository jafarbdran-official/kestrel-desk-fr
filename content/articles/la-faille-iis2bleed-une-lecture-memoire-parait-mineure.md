---
title: "La faille IIS2Bleed : une lecture mémoire paraît mineure jusqu’à ce qu’une clé de chiffrement apparaisse dedans"
date: "2026-12-18"
category: "Vulnérabilités"
slug: "la-faille-iis2bleed-une-lecture-memoire-parait-mineure"
summary: "Le 16 décembre, Microsoft a mis à jour son avis sur une faille dans le pilote HTTP.sys du noyau Windows pour indiquer qu'il avait des « preuves fiables » d'exploitation à cette date. La faille est suivie sous CVE-2026-145705 et connue comme IIS2Bleed, porte un score de 7,5 et avait été corrigée dans la livraison Patch Tuesday de décembre, selon SecurityWeek."
cover: "/assets/covers/la-faille-iis2bleed-une-lecture-memoire-parait-mineure.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Le 16 décembre, Microsoft a mis à jour son avis sur une faille dans le pilote HTTP.sys du noyau Windows pour indiquer qu'il avait des « preuves fiables » d'exploitation à cette date. La faille est suivie sous CVE-2026-145705 et connue comme IIS2Bleed, porte un score de 7,5 et avait été corrigée dans la livraison Patch Tuesday de décembre, selon SecurityWeek. Le site a aussi rapporté que l'agence américaine de cybersécurité CISA l'a ajoutée à son catalogue des vulnérabilités exploitées connues et a ordonné aux agences fédérales de corriger avant le 19 décembre.

Dans sa classification technique, la faille est une lecture hors limites : l'attaquant lit une mémoire qui n'est pas la sienne, à distance et sans authentification, depuis un processus aux privilèges supérieurs aux siens. Cette classe a une réputation trompeuse. On la lit comme une « fuite d'informations » et on la place donc en fin de liste de priorités, alors qu'elle est en fait le vol de secrets. Ce que l'attaquant lit n'est pas du texte en transit mais le contenu mémoire d'un serveur qui fait tourner une application web.

Des chercheurs de HWG Sababa et Equixly, Pietro Foroni, Daniele Farronato et Alessio Dalla Piazza, ont indiqué que la faille permet de faire fuiter les machineKeys, la clé qu'IIS utilise pour signer l'état de session, avec des chaînes de connexion à des bases de données, des fichiers en cache et le contenu de pages d'autres utilisateurs. Le 8 décembre, ils ont publié des détails techniques et une démonstration fonctionnelle d'exploitation, selon SecurityWeek.

La phrase qui fait passer la faille de « modérée » à « grave » est celle-ci : la clé fuitée est celle qui protège l'objet d'état qu'ASP.NET désérialise à chaque requête. Qui détient la clé peut fabriquer un état correctement signé, et qui peut le faire peut amener le serveur à désérialiser des données de son choix, un chemin qui finit en exécution de code à distance. Une faille lue comme une lecture mémoire devient le premier maillon d'une chaîne qui aboutit au contrôle total du serveur.

La cause technique directe est plus précise que le mot « bug ». Selon la description des chercheurs, il y a un compteur de plage obsolète dans HTTP.sys : après avoir écarté une plage non satisfiable, le pilote utilise encore le compteur d'origine pour construire la réponse, si bien que la partie excédentaire de la réponse dépasse le tampon du fichier vers la mémoire adjacente. L'erreur est dans la comptabilité, pas dans la vérification d'identité, et c'est pourquoi ni mot de passe ni pare-feu ne protège.

La population exposée n'est pas tout serveur IIS mais les applications qui utilisent HTTP.sys pour servir du trafic HTTP/2 ou HTTP/3 avec traitement de plages, c'est-à-dire des requêtes qui demandent une partie d'un fichier. C'est exactement la fonction dont ont besoin les sites de médias, de fichiers et de rapports, et ce sont souvent des points d'entrée ouverts sans compte utilisateur, car leur travail est de remettre un fichier à n'importe quel visiteur. Qui croit son serveur hors de danger parce qu'il n'expose pas IIS au monde devrait poser une question : sert-il des fichiers par plages sur HTTP/2 ?

La faille a un contexte qui la rend plus dangereuse qu'elle n'en a l'air. Elle est apparue dans l'actualité avec deux autres : CVE-2026-142748 dans .NET Framework, connue comme NemesIIS, et CVE-2026-105519 dans IIS, exploitée comme zero-day. ConnectWise a dit que les attaquants ont commencé à scanner les serveurs exposés le 11 décembre, et Health-ISAC a publié le même jour un rapport mentionnant « un rapport de membre sur une exploitation active » de la faille. Selon le site allemand heise, un ver se propage déjà via NemesIIS.

Cette chronologie signifie que la fenêtre d'exposition ne s'est pas ouverte le jour du correctif mais le jour de la publication de l'exploit fonctionnel, le 8 décembre. Qui a corrigé au Patch Tuesday a été protégé de l'exploitation qui a suivi ; qui a corrigé après le 16 décembre a laissé la porte ouverte au moins huit jours à un outil publié, et à un scan commencé le 11.

La décision d'un administrateur système ne s'arrête pas au correctif. La première étape est de corriger immédiatement, et les agences fédérales doivent le faire avant le 19. La deuxième compte davantage : traiter tout secret passé par la mémoire de ce serveur comme exposé, en commençant par les machineKeys. Faire tourner la machineKey invalide tout état de session existant, une mesure pénible car elle déconnecte les utilisateurs, et c'est pourquoi elle est souvent reportée, ce sur quoi un attaquant compte exactement.

La troisième étape est de chercher dans les journaux la chaîne : requêtes avec des en-têtes de plage étranges ou chevauchants, puis requêtes ultérieures avec un état correctement signé que l'application n'a pas créé, puis une activité inhabituelle du processus du service web. La quatrième est de restreindre l'accès du serveur aux réseaux de confiance là où c'est possible, car la faille est exploitée à distance sans compte.

Pour qui ne peut pas corriger tout de suite, l'alternative citée par SecurityWeek est de désactiver HTTP/2 et HTTP/3 dans HTTP.sys, avec un avertissement explicite : les applications qui dépendent de ces protocoles cesseront de fonctionner. C'est un vrai choix d'ingénierie et non une solution magique, car il échange de l'exposition contre une panne, et la décision revient à qui sait quel service tourne sur quel protocole.

La notation mérite une pause. Un 7,5 est classé « élevé » et non « critique », et pourtant la CISA l'a listée et a exigé une correction en deux jours. La raison est que le score mesure l'impact de la faille elle-même, pas son impact dans une chaîne. Une faille qui livre une clé ouvre d'autres portes, et son effet ne se mesure pas à ce qu'elle fait mais à ce que d'autres font à cause d'elle. C'est une faiblesse permanente des systèmes de notation qu'on lit comme s'ils étaient des décisions.

Ce qui reste inconnu doit être dit : combien de serveurs ont réellement été exploités, si la clé volée a servi à exécuter du code avant la correction, et qui est derrière l'exploitation. Microsoft n'a pas publié d'indicateurs détaillés, et la CISA n'a rien dit sur l'identité des attaquants. Ce qui est établi, c'est qu'une faille de lecture dans le noyau d'un service web est devenue un chemin vers l'exécution de code, et que le correctif a fermé le chemin sans fermer la possibilité que quelqu'un l'ait déjà parcouru.

Ailleurs sur ce site : le retour de ZTE en Syrie, la Protection Avancée de Google et le chiffrement résistant au quantique.

Aussi en arabe : النسخة العربية · et en anglais : English version.
