---
title: "Une faille notée 10 dans les pare-feu Cisco : l’appareil qui garde la porte est la porte"
date: "2026-12-18"
category: "Vulnérabilités"
slug: "une-faille-notee-10-dans-les-pare-feu-cisco-l-appareil"
summary: "Le 16 décembre, Cisco a publié un avis de sécurité indiquant que des attaquants avaient exploité une faille critique dans ses appareils Secure Firewall, lignes ASA et FTD, suivie sous CVE-2026-131524 et notée 10 sur 10, selon SecurityWeek."
cover: "/assets/covers/une-faille-notee-10-dans-les-pare-feu-cisco-l-appareil.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Le 16 décembre, Cisco a publié un avis de sécurité indiquant que des attaquants avaient exploité une faille critique dans ses appareils Secure Firewall, lignes ASA et FTD, suivie sous CVE-2026-131524 et notée 10 sur 10, selon SecurityWeek. L'entreprise dit que la cause est une mauvaise gestion d'un tampon interne, et qu'une requête HTTP forgée peut faire planter l'appareil ou exécuter du code avec des privilèges root.

Ce qui distingue cette faille de centaines de similaires, ce n'est pas sa note mais sa position. L'appareil touché est celui qui termine les connexions VPN, la porte par laquelle les salariés passent pour atteindre le réseau interne. Quand la faille est dans le service VPN de cet appareil, l'attaquant n'a pas besoin de chercher un chemin vers l'intérieur ; il se tient sur le seuil que tout le monde a construit pour pouvoir entrer.

L'entreprise a défini l'exposition de façon étroite, et cela mérite attention : seuls les appareils sous une version vulnérable avec certaines configurations activées, à savoir le VPN d'accès distant IKEv2 avec services clients, ou la fonction SSL VPN. Elle a dit qu'il n'existe pas de contournement évitant le correctif. Cela signifie que la première tâche n'est pas de corriger mais d'inventorier : notre appareil offre-t-il ce service ? Beaucoup d'organisations achètent un pare-feu avec des fonctions qu'elles n'utilisent jamais et ignorent lesquelles sont actives jusqu'à ce que quelqu'un demande.

Cisco a déclaré dans son avis que son équipe de réponse aux incidents de sécurité produit « a eu connaissance d'une exploitation active de cette vulnérabilité » en novembre 2026. L'écart entre la date de connaissance et la date d'annonce est d'un mois entier, et cet écart mérite d'être lu plutôt que passé. L'entreprise n'a pas dit qui est derrière l'attaque, combien d'organisations ont été touchées, ni quand les intrusions ont commencé. Un lecteur doit comprendre que le silence sur ces détails dans un avis technique n'est pas un oubli ; c'est une partie d'un avis technique.

La CISA a ajouté la faille à son catalogue des vulnérabilités exploitées connues le jour même et a ordonné aux agences fédérales de corriger avant le 19 décembre, avec un « triage forensique », c'est-à-dire une vérification de l'entrée réelle d'un attaquant avant le correctif. La différence entre corriger et vérifier est celle entre fermer la porte et savoir qui est passé, et la nouvelle directive américaine exige désormais les deux.

La faille a été corrigée en septembre, dans les versions ASA 9.16.4.103, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 et 9.24.1.26, et dans les versions FTD de 7.0.10 à 10.1.0. Cisco a dit que l'appareil Firewall Management Center n'est pas touché. Ici apparaît l'erreur pratique la plus fréquente : une organisation a corrigé en septembre, a estimé avoir fini, puis l'exploitation est arrivée en novembre. Le correctif de deux mois plus tôt n'était pas l'erreur ; le sentiment que l'affaire était réglée l'était.

La partie la plus dangereuse de l'avis est celle que peu lisent : les versions de durcissement de septembre ne protègent pas contre quatre autres failles trouvées par des chercheurs d'Armadin et WatchTowr, touchant des appareils avec SSL VPN actif et un groupe de tunnel configuré avec authentification interactive. La première permet d'obtenir une connexion SSL VPN et de se connecter sans s'authentifier, CVE-2026-131525. La deuxième permet de détourner la tentative de connexion en cours d'un autre utilisateur et de se connecter sans mot de passe, CVE-2026-131527. La troisième permet d'annuler la connexion d'un autre utilisateur, CVE-2026-131526. La quatrième permet de détourner une session VPN en attente d'un autre utilisateur, CVE-2026-131529.

Ces quatre signifient qu'un appareil avec une faille d'exécution de code a aussi des failles de contournement d'authentification à la même porte. La deuxième est la pire en usage réel, car elle ne demande ni mot de passe ni secret, seulement d'attendre qu'un salarié commence à se connecter et de prendre la tentative. Le résultat est que corriger vers la version de septembre laisse une organisation se dire protégée alors qu'elle ne l'est pas.

L'entreprise a publié des correctifs pour ces quatre dans ASA 9.20.4.54, 9.22.3.50 et 9.24.10.3, et des hotfixes pour FTD numérotés 7.4.12-HZ-3, 7.6.10-ES-1, 10.1.1-F-2 et 10.1.1-E-1, et a dit avoir aussi corrigé le service cloud Secure Access et ne pas avoir connaissance d'exploitation de ces quatre. Heise a noté que des attaques ont visé une faille SSL VPN dans des pare-feu Cisco vers octobre, ce qui relie cette chaîne dans le temps.

La décision d'un responsable réseau tient en cinq points. D'abord ne pas corriger vers la première version corrigée mais vers la plus récente, car la première est sortie avant que les quatre autres soient trouvées. Ensuite inventorier qui utilise vraiment le VPN d'accès distant, car une configuration inutilisée peut être active par défaut. Puis examiner l'appareil plutôt que la faille : sessions VPN étranges, nouveaux comptes, trous dans les journaux d'authentification. Ensuite réinitialiser chaque mot de passe et compte de service passé par cet appareil, car un appareil avec autant d'autorité sait beaucoup. Enfin fixer une date permanente de revue des versions, car les failles de bord n'arrivent pas une seule fois.

Le groupe qui se croit à l'abri est probablement le plus exposé : l'organisation qui dépend d'un seul VPN pour tout son personnel distant et n'a pas de chemin alternatif. Elle n'a pas l'option de couper le service avant de corriger, car couper, c'est couper le travail. Les entreprises avec une alternative, comme une passerelle d'accès moderne ou une route temporaire, décident vite ; celles sans alternative décident tard.

La note mérite une pause. Un 10 signifie le maximum, mais pas que chaque appareil soit exposé, car l'entreprise a dit que des configurations précises sont une condition. Cette contradiction apparente traverse toutes ces failles : le chiffre parle du pire cas, le texte d'un cas plus étroit. Un bon lecteur lit les deux et demande si sa configuration tombe dans la plage, et ne répond pas de mémoire.

Ce qui reste inconnu doit être dit : qui a exploité la faille, combien d'organisations ont été touchées et si les quatre autres ont été utilisées dans la nature. Ce qui est établi, c'est qu'un pare-feu avec un 10 dans son service VPN a été exploité un mois avant l'annonce, que le correctif de septembre ne suffisait pas, et que l'appareil qui garde la porte était la porte.

Ailleurs sur ce site : le retour de ZTE en Syrie, la Protection Avancée de Google et le chiffrement résistant au quantique.

Aussi en arabe : النسخة العربية · et en anglais : English version.
