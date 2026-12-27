---
title: "WhatsApp sur iPhone : un compte qui envoie des messages en votre nom, une liste d'appareils liés vide, et aucune alerte"
date: "2026-12-27"
category: "Vulnérabilités"
slug: "whatsapp-zero-click-ios16"
summary: "En quelques jours de mai 2026, des personnes en Italie ont commencé à recevoir des messages de connaissances leur demandant : pourquoi me demandes-tu un virement ? La question était juste, car les messages venaient bien de leurs numéros, de leurs propres comptes WhatsApp, et ils n'avaient rien écrit. Le plus étrange est qu'en ouvrant la section des appareils liés, ils ne trouvaient aucun appareil "
cover: "/assets/covers/whatsapp-zero-click-ios16.webp"
tags: ["WhatsApp", "iPhone", "sans clic", "Apple", "sécurité des téléphones", "fraude financière"]
---

En quelques jours de mai 2026, des personnes en Italie ont commencé à recevoir des messages de connaissances leur demandant : pourquoi me demandes-tu un virement ? La question était juste, car les messages venaient bien de leurs numéros, de leurs propres comptes WhatsApp, et ils n'avaient rien écrit. Le plus étrange est qu'en ouvrant la section des appareils liés, ils ne trouvaient aucun appareil inconnu, aucune session nouvelle, aucune trace d'un intrus. Un compte qui fonctionne d'ailleurs, et un écran qui dit que tout est normal.

Ces cas sont arrivés chez Forenser, la société italienne d'informatique forensique, qui a publié son analyse le 22 mai 2026, puis ont été repris par des organismes nationaux : le centre national de cybersécurité espagnol a publié une analyse le 28 août 2026, une agence thaïlandaise a émis un avertissement le 26 mai 2026, et des médias spécialisés dans le suivi des vulnérabilités ont suivi l'affaire.

### Ce que l'enquête a trouvé

Forenser a réuni des cas d'une similitude frappante. Tous étaient des iPhone, du 8 au 14, dont X, XR, XS, 11, SE, 12 et 13, tous sous une version d'iOS 16. Les attaquants n'écrivaient qu'à des contacts récents, ceux avec qui le titulaire avait parlé peu avant, et n'atteignaient pas les conversations anciennes ou archivées. Ils demandaient des virements. Et aucun titulaire n'a rapporté avoir fait quoi que ce soit qui permette l'accès : ni code scanné, ni code de vérification partagé, ni appareil appairé.

C'est ce qui distingue le cas de la technique dite d'appairage fantôme, où l'attaquant convainc la victime de scanner un code ou d'envoyer un code de vérification. Ici, aucune action de la victime, et c'est pourquoi l'analyse a conclu à une attaque sans clic, c'est-à-dire que l'exploitation se produit avant que l'utilisateur voie quelque chose qu'il puisse refuser.

La preuve technique vient des journaux système d'une copie forensique d'un appareil. Les analystes ont trouvé dans les journaux de WhatsApp une séquence continue d'événements de resynchronisation, comme si l'application renégociait sans cesse sa session avec les serveurs de WhatsApp. Ce n'est pas un comportement normal, c'est la trace de deux extrémités qui se disputent la même session, le téléphone de son propriétaire et une autre session qui cherche à rester ouverte. À côté de cela sont apparues des erreurs liées au traitement des images, un détail qui allait mener à la première vulnérabilité.

### La chaîne sur laquelle repose l'hypothèse

L'enquête a relié les cas à une chaîne de deux vulnérabilités connues, toutes deux corrigées en 2025, mais les appareils restés sur une ancienne version d'iOS 16 sont demeurés exposés.

La première est celle d'Apple, connue sous CVE-2025-43300, une écriture hors limites dans le composant ImageIO chargé du traitement des images, c'est-à-dire qu'une image soigneusement construite peut corrompre la mémoire de l'appareil. Apple a indiqué dans son avis avoir connaissance d'un rapport selon lequel le problème aurait pu être exploité dans une attaque extrêmement sophistiquée contre des personnes précises. Elle a été corrigée dans des mises à jour d'août et septembre 2025, dont une version destinée aux appareils anciens qui ne peuvent pas passer à des versions plus récentes du système.

La seconde est celle de WhatsApp, connue sous CVE-2025-55177, que l'avis de WhatsApp décrit comme une autorisation incomplète des messages de synchronisation d'appareils liés dans l'application iPhone avant la version 2.25.21.73, et avant 2.25.21.78 dans l'application entreprise et celle pour Mac, et qui aurait pu permettre à un utilisateur sans lien avec le compte de déclencher le traitement de contenus depuis une adresse choisie par l'attaquant sur l'appareil visé. WhatsApp ajoute estimer que cette vulnérabilité, combinée à une vulnérabilité au niveau du système d'exploitation sur les plateformes Apple, aurait pu être exploitée dans une attaque sophistiquée contre des utilisateurs précis.

Lisez les deux phrases ensemble : une faille qui pousse l'appareil à traiter du contenu, et une faille dans le traitement des images qui se transforme en corruption de mémoire. C'est ce que signifie chaîne dans cette classe d'attaques, où une seule faille ne suffit pas et où deux sont combinées pour franchir une étape qui protégeait l'utilisateur.

### Pourquoi aucun appareil inconnu n'apparaissait

C'est le point qui désoriente la victime et qui rend le démenti facile. La section des appareils liés est faite pour afficher les sessions appairées de manière connue, et ici la session n'a pas été enregistrée comme appareil lié au sens habituel, elle est apparue dans les journaux comme une concurrence pour la même session. L'absence d'appareil inconnu n'est donc pas une preuve d'innocence, elle fait partie du fonctionnement de l'attaque, et la leçon pratique est que l'absence de trace n'est pas la sécurité.

### Qui est réellement exposé

Le premier exposé est celui qui possède un iPhone du 8 au 14 sous iOS 16 et n'a mis à jour ni le système ni l'application. Ce n'est pas un petit groupe : des appareils comme l'iPhone 8 et l'iPhone X ne peuvent pas passer aux versions récentes du système d'Apple et restent sur la branche 16, ce qui explique précisément qu'Apple ait publié en septembre 2025 une mise à jour pour cette branche. Un appareil ancien n'est donc pas seulement un appareil lent, c'est un appareil qui cesse de recevoir les correctifs sauf si son propriétaire décide de les installer.

Le second groupe est celui qui croit que l'affaire concerne l'Italie. Les cas ont été recensés en Italie parce qu'une société d'investigation italienne les a réunis, non parce que l'attaque est italienne. Les vulnérabilités étaient connues dans le monde entier, et la situation des appareils anciens dans la région arabe n'est pas différente d'ailleurs.

Ne sont pas exposés au même sens les utilisateurs d'un iPhone récent avec système et application à jour, et les utilisateurs d'Android, car la chaîne décrite concerne la plateforme d'Apple et l'application qui y tourne. Cela ne rend pas Android sûr contre tout, seulement que cette attaque précise ne s'y applique pas.

### Ce que l'utilisateur fait aujourd'hui

D'abord et surtout, mettre à jour le système et l'application. Mettre à jour WhatsApp seul ne suffit pas si la première faille est dans le système, et mettre à jour le système seul ne suffit pas si la seconde est dans l'application, d'où la répétition du conseil de mettre à jour les deux.

Deuxièmement, activer la vérification en deux étapes avec un code PIN dans WhatsApp. Elle n'empêche pas ce type d'exploitation, mais elle empêche la conséquence la plus dangereuse ensuite : que le numéro soit réenregistré sur un autre appareil.

Troisièmement, verrouiller des conversations. L'équipe de Forenser a observé que les conversations verrouillées ne pouvaient être ni lues par l'attaquant ni écrites à leurs propriétaires, ce qui suffit à verrouiller celles qui portent des informations sensibles ou professionnelles.

Quatrièmement, expulser la session non autorisée. Forenser indique que ce qui a paru efficace dans les cas examinés est de mettre à jour l'application ou de l'installer sur un appareil neuf avec une nouvelle authentification. C'est par cette porte qu'entre la mesure qui circule : se connecter au compte depuis un téléphone Android puis revenir à l'iPhone, ce qui est au fond une nouvelle authentification sur un autre appareil. L'important est de le dire clairement : WhatsApp n'a pas publié cette mesure comme solution confirmée, et la source qui la décrit est une enquête forensique sur un nombre limité de cas, elle est donc recommandée comme précaution et non comme garantie, tandis que la mise à jour du système et de l'application reste la mesure confirmée.

Cinquièmement, prévenir les contacts. La victime ne sait généralement pas qui a reçu les messages, et le mieux est un message clair : si un message de mon numéro vous demande de l'argent, il ne vient pas de moi.

Sixièmement, pour celui qui reçoit la demande : toute demande de virement par WhatsApp se vérifie par un appel téléphonique direct, non en répondant dans la même conversation, car la réponse peut être lue par l'attaquant sans atteindre le titulaire. Ce point seul évite beaucoup de dégâts, car toute la chaîne se termine par un virement.

### Ce qui reste inconnu

Trois choses que les sources disponibles ne peuvent trancher. Premièrement, WhatsApp n'a pas publié de déclaration confirmant que les cas de mai 2026 sont la même chaîne corrigée en 2025, et le lien est pour l'instant une hypothèse technique construite par une enquête forensique et reprise par un centre national de réponse, non une confirmation de l'entreprise. Deuxièmement, l'auteur de l'attaque n'est pas identifié et il n'y a pas d'attribution officielle. Troisièmement, ce qui s'est passé après l'entrée n'est pas entièrement documenté : si cela s'est limité aux conversations récentes, si des messages jamais écrits ont été lus, et s'il restait une trace après la mise à jour.

En 2025, lors de la correction, WhatsApp a indiqué avoir notifié moins de deux cents utilisateurs qu'elle pensait possiblement touchés, et Apple a indiqué que l'exploitation était sophistiquée et visait des personnes précises. Cela place l'attaque dans la catégorie du ciblage et non de la diffusion large, une distinction qui compte pour le lecteur ordinaire : tout utilisateur n'est pas une cible, mais tout utilisateur peut fermer la porte avec une mise à jour qui coûte quelques minutes.
