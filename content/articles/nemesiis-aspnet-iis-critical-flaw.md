---
title: "La faille « NemesIIS » : des serveurs Windows compromis en une seule requête, quelques heures après le correctif"
date: "2026-12-10"
category: "Vulnérabilités"
slug: "nemesiis-aspnet-iis-critical-flaw"
summary: "Lire cet article en arabe : version arabe de ce rapport…"
cover: "/assets/covers/nemesiis-aspnet-iis-critical-flaw.webp"
tags: ["Technologie", "Vulnérabilités"]
---

L'Agence américaine de cybersécurité et de sécurité des infrastructures (CISA) a publié le 10 décembre une alerte urgente demandant aux organisations de corriger une faille critique dans les serveurs Windows qui hébergent d'anciens sites ASP.NET, après que son exploitation réelle a été observée dans des attaques commencées dans les heures mêmes où Microsoft a publié sa mise à jour de sécurité, le 8 décembre. La faille porte le numéro CVE-2026-142748, s'appelle « NemesIIS » et sa gravité est notée 9,8 sur 10.

La description technique courte est que l'attaquant n'a besoin ni de mot de passe, ni de compte, ni d'interaction d'un utilisateur : une seule requête HTTP soigneusement conçue suffit à exécuter du code sur le serveur avec les permissions de l'application web. Cela signifie que tout serveur sous Windows Server avec ASP.NET classique activé peut être exposé, même s'il n'héberge qu'une page par défaut.

### Pourquoi elle est si grave

Le danger ne vient pas d'une application précise mais d'une couche partagée : la faille se situe dans le pipeline de compilation dynamique d'ASP.NET lui-même, le composant qui transforme les pages web en code exécutable. Toute application qui dépend de cette couche est donc concernée, y compris des produits très répandus comme Exchange avec Outlook sur le web, SharePoint, le portail RD Web Access pour le bureau à distance, les serveurs de mise à jour Windows (WSUS) et les passerelles Citrix.

Palo Alto Networks a estimé, dans une analyse publiée par son unité Unit 42, que le balayage mené la semaine précédant le correctif, entre le 2 et le 8 décembre, a relevé plus de 1,2 million d'instances ASP.NET exposées à internet réparties sur environ 869 000 adresses IP, et que plus de 90 pour cent d'entre elles faisaient tourner le service IIS de Microsoft. Ces chiffres ne signifient pas que tous ces serveurs sont compromis, mais ils signifient que la surface d'attaque potentielle est énorme.

### Comment elle fonctionne

La faille est une chaîne de trois défauts logiques dans IIS et ASP.NET, selon les analyses publiées par les sociétés de sécurité. Elle commence par un chemin dans l'adresse de plus de 259 caractères contenant des segments à points multiples, ce qui pousse l'ancien contrôle de chemin du framework .NET vers une routine de repli qui n'empêche pas de sortir du dossier du site vers des fichiers système de Windows. Un jeton de session sans cookies combiné à une séquence de deux points crée ensuite un décalage de pointeur dans un module de filtre d'IIS, si bien qu'IIS et ASP.NET ne s'accordent plus sur la frontière entre le chemin et la requête. Enfin, des guillemets et des séparateurs de ligne encodés en Unicode sont introduits dans le compilateur ASP.NET, qui construit du code VB.NET exécuté dans le processus de travail d'IIS avec les permissions du compte du pool d'applications.

L'ironie pratique est que le succès de l'attaque n'apparaît pas forcément dans les journaux du serveur : le serveur peut renvoyer un code d'erreur 500 ou 404 alors que l'exécution a bien eu lieu. C'est pourquoi les sociétés d'analyse ont mis en garde contre l'idée de prendre un code d'erreur pour preuve qu'un serveur est protégé.

### Ce qui s'est passé après le correctif

Microsoft a publié la mise à jour le 8 décembre et indiqué dans son avis n'avoir observé aucune exploitation au moment de la publication, tout en la jugeant probable. Quelques heures plus tard, le service GreyNoise a relevé de véritables tentatives d'exploitation, et le 9 décembre la CISA a ajouté la faille à son catalogue des vulnérabilités exploitées connues, en fixant aux agences fédérales civiles une échéance de correction au 12 décembre.

La société Huntress a observé une escalade rapide : 532 serveurs touchés à 16 h 37 le 9 décembre, puis 1 579 serveurs dans environ 1 437 organisations à 21 h 00, puis 2 261 hôtes à 02 h 30 le 10 décembre. La société indique que la plupart des serveurs compromis n'ont fait l'objet que de sondages, les attaquants exécutant de simples commandes de reconnaissance comme le nom d'utilisateur, le nom de la machine et la configuration réseau, tandis qu'une minorité a connu une activité ultérieure : des webshells, des tentatives de vol d'identifiants, du minage de cryptomonnaies et des logiciels malveillants.

Le constat le plus grave des analystes est le vol de la clé machine (machineKey) d'ASP.NET dans certains cas : un petit fichier est chargé en mémoire du service IIS sans être écrit sur le disque, et la clé qui protège le « ViewState » en est extraite. Cela signifie que corriger le serveur seul peut ne pas suffire, car qui détient la clé peut revenir dans l'environnement par des requêtes qui semblent légitimes.

### Que faire maintenant

La première étape est d'installer les mises à jour de .NET Framework publiées le 8 décembre et de redémarrer le serveur. L'insistance sur le redémarrage est volontaire : les composants touchés restent en mémoire jusqu'au redémarrage du système, et il ne suffit pas qu'un outil de gestion des correctifs affiche la mise à jour comme « installée » alors qu'un redémarrage est en attente. La priorité va aux serveurs exposés à internet sur les ports 443 et 80, puis aux serveurs internes pour empêcher les déplacements latéraux.

Après l'installation, il faut faire tourner les clés machine d'ASP.NET puis redémarrer IIS ou le serveur pour appliquer le changement, ce que la CISA et les sociétés d'analyse décrivent comme la meilleure mesure de remédiation pour les environnements qui ont pu être touchés. Et si la correction immédiate est impossible, les règles de pare-feu applicatif (WAF) ne servent que de mesure temporaire, et non de substitut à la mise à jour.

Il faut y ajouter la recherche dans les journaux de signes d'exploitation : chemins longs contenant des segments à points multiples, jetons de session sans cookies, délimiteurs Unicode encodés et appels inattendus au compilateur vbc.exe depuis le processus de travail w3wp.exe. Ce dernier signe est précisément ce que cherchent les enquêteurs sur le serveur lui-même.

Et un détail doit être connu de qui administre des systèmes anciens : la société de sécurité Kudelski a rapporté que Microsoft n'a pas listé de mise à jour pour Windows Server 2012 et 2012 R2, ce qui signifie les traiter comme des systèmes touchés sans correctif disponible, et migrer vers un serveur plus récent ou isoler le service.

### Le contexte plus large

Cette faille arrive dans une semaine chargée d'avertissements de sécurité : l'Agence américaine de sécurité nationale a demandé le 2 décembre d'accélérer le passage à une cryptographie résistante à l'informatique quantique, après que Anthropic et OpenAI ont révélé des constats sur des faiblesses dans certains systèmes de chiffrement utilisés aujourd'hui. Les deux sujets sont techniquement différents, mais le message est le même : l'infrastructure dont dépend internet est corrigée plus lentement qu'elle n'est exploitée.

### Mon point de vue

Je pense que la vraie nouvelle de cette faille n'est pas la note de 9,8, mais l'écart de temps : une mise à jour le 8, une exploitation relevée le jour même, une échéance fédérale quatre jours plus tard. Cet écart est devenu la nouvelle norme, et les organisations n'ont plus le temps de tester les mises à jour par étapes comme elles le faisaient il y a des années.

Et le plus important à mon sens est que la faille réside dans un composant dont beaucoup d'organisations ignorent qu'elles l'utilisent. Une ancienne application construite il y a dix ans, ou un portail de messagerie dont plus personne ne se souvient qui l'a installé, suffit comme point d'entrée. Ce qui m'inquiète le plus dans notre région, c'est que beaucoup de ces systèmes sont administrés sans inventaire clair de ce qui tourne dessus, et restent donc sans correctif non par négligence mais parce que personne ne sait qu'ils existent.

Et je conseille aux responsables deux choses simples avant la fin de la semaine : inventorier tout ce qui tourne sur IIS dans leur réseau, et mettre à jour d'abord ce qui fait face à internet. Cet inventaire leur sert pour cette faille et pour toutes celles qui viendront, et il coûte moins cher que n'importe quel produit de protection qu'ils achèteront ensuite.

Traduction automatique de l'original arabe ; non relue par un éditeur humain. L'édition arabe est la version de référence.
