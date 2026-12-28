---
title: "Une sauvegarde infectée n’est pas une sauvegarde : ce que le dossier coréen a révélé sur l’attaque contre LG"
date: "2026-12-18"
category: "Sécurité des entreprises"
slug: "une-sauvegarde-infectee-n-est-pas-une-sauvegarde-ce"
summary: "Le 17 décembre, un rapport d'incident KISA déposé par LG Electronics est devenu public, obtenu par le député Kim Jang-kyom, de la commission Science, TIC, Radiodiffusion et Communications de l'Assemblée nationale. Le rapport dit que l'attaque de rançongiciel a atteint non seulement des serveurs internes mais aussi les sauvegardes censées les restaurer."
cover: "/assets/covers/une-sauvegarde-infectee-n-est-pas-une-sauvegarde-ce.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

Le 17 décembre, un rapport d'incident KISA déposé par LG Electronics est devenu public, obtenu par le député Kim Jang-kyom, de la commission Science, TIC, Radiodiffusion et Communications de l'Assemblée nationale. Le rapport dit que l'attaque de rançongiciel a atteint non seulement des serveurs internes mais aussi les sauvegardes censées les restaurer. Cette seule phrase mérite un article, car elle renverse l'hypothèse sur laquelle beaucoup de dirigeants bâtissent leur stratégie : nous avons une sauvegarde, donc nous sommes protégés.

Ce n'est pas l'incident de LG Energy Solution qui a arrêté la production dans 15 usines il y a deux semaines. C'est un dossier distinct concernant LG Electronics, et le ministère coréen de la Science et des TIC a jugé liés les incidents chez LG Electronics, LG CNS et LG Energy Solution, en formant le 11 décembre une équipe d'enquête conjointe public-privé.

Selon le rapport, le rançongiciel s'est propagé via des PC cloud d'une filiale vers des serveurs internes et vers les PC cloud de travail de LG Electronics elle-même, des bureaux virtuels diffusés depuis un centre de données central. Le rapport indique que les sauvegardes de restauration ont elles aussi été infectées.

La chronologie est précise. LG Electronics a consigné l'incident le 7 décembre à 20h43 et l'a détecté à 21h54, un écart d'une heure et 11 minutes. Le même matin, l'entreprise avait informé dirigeants et salariés que les services de PC cloud seraient suspendus pour des inspections de sécurité. LG CNS, qui exploite les PC cloud de travail dans les filiales du groupe LG, a vu une activité inhabituelle sur un serveur de gestion le 6 décembre à 11h42, environ 33 heures et une minute avant que LG Electronics ne consigne des dommages. Après avoir constaté que les mots de passe administrateur des serveurs de gestion et des baies de stockage avaient été changés, elle a bloqué et isolé les systèmes touchés. Le 7 décembre, LG CNS a dit que les systèmes de certaines filiales étaient restaurés et fonctionnaient ; ce soir-là, LG Electronics subissait les dommages du rançongiciel.

Trente-trois heures entre une anomalie sur un serveur de gestion et des dommages consignés chez une filiale. Cet écart n'est pas un détail administratif ; c'est là que se situe la défaillance. Dans les réseaux qui partagent une couche de gestion, le risque n'est pas dans chaque entreprise séparément mais dans la couche depuis laquelle toutes sont administrées. Un serveur de gestion qui détient les mots de passe des serveurs de gestion et des baies de stockage est la clé qui ouvre toutes les portes, et qui l'atteint n'a pas besoin de compromettre chaque entreprise, seulement de changer des mots de passe et de se déplacer.

C'est ici que les PC cloud comptent. Un bureau virtuel paraît à l'utilisateur une machine séparée, mais c'est une session sur un serveur central. Si ces sessions sont administrées au même niveau que les serveurs eux-mêmes, passer d'une machine à l'autre ne demande pas un nouveau phishing, seulement une permission. C'est pourquoi le rapport décrit une propagation via les PC cloud d'une filiale : le chemin n'était pas une faille dans une application mais une confiance excessive dans une couche partagée.

Le constat le plus pratique est que les sauvegardes se trouvaient dans le périmètre de l'infection. Cela arrive quand les sauvegardes sont sur le même réseau, administrées avec les mêmes comptes et stockées sur des appareils joignables depuis la même console. Dans ce cas la sauvegarde n'est pas un filet de sécurité mais une deuxième copie du problème.

Le test qui sépare les deux états est simple : un attaquant qui détient les droits d'administrateur sur le réseau peut-il supprimer ou chiffrer les sauvegardes ? Si la réponse est oui, la sauvegarde n'en est pas une au sens de la sécurité. Une sauvegarde qui fonctionne vit sous une authentification séparée, dans un compte non utilisé pour le travail quotidien, idéalement immuable pendant une période ou entièrement hors ligne. Et le vrai test n'est pas « avons-nous une copie ? » mais « avons-nous restauré depuis elle, de zéro, combien de temps cela a-t-il pris, et avons-nous évité d'utiliser le compte administrateur pour le faire ? ».

Le dossier laisse deux questions ouvertes, selon le récit de DFIR Wire : LG Electronics figurait-elle parmi les filiales dont les systèmes ont été restaurés le 7 décembre, et le processus de restauration lui-même a-t-il aidé à propager le rançongiciel. La seconde est parfaitement légitime. Remettre en ligne un système chiffré ou compromis peut le reconnecter à l'infrastructure partagée, et si la copie utilisée pour la restauration était infectée, la restauration devient une réinfection.

Un plan de reprise n'est donc pas une étape technique mais une décision sur l'ordre : quel système revient d'abord, à quel réseau il se connecte, qui vérifie qu'il est propre avant de le connecter, et qui a l'autorité d'arrêter la restauration si de nouveaux signes apparaissent. Les entreprises qui planifient la reprise seulement par importance métier découvrent en plein incident que le bon ordre est celui de la propreté, pas de l'importance.

### Ce que doit faire une organisation qui exploite des bureaux virtuels

Cinq étapes, toutes possibles avant un incident. D'abord séparer la couche de gestion des bureaux virtuels du réseau de travail et n'y accéder que depuis un réseau de gestion dédié avec une authentification forte. Ensuite ne pas stocker les mots de passe des serveurs de stockage dans le système depuis lequel tout est administré, car cela transforme une brèche en brèche totale. Puis sauvegarder sous authentification séparée, avec une copie immuable ou hors ligne. Ensuite exécuter un test de restauration documenté avec un temps mesuré, car un plan non testé n'est pas un plan. Enfin surveiller le chiffrement massif, car un rançongiciel se détecte souvent par un motif : fichiers qui changent vite, nouvelles extensions, services qui s'arrêtent.

Cet incident n'est ni coréen ni celui d'une seule entreprise. La région arabe avance vite vers les bureaux virtuels et le cloud dans les banques, les télécoms et l'administration, et beaucoup de ces projets sont menés avec un budget centré sur la performance et le coût, laissant la couche de gestion comme dernier point du contrat. Le cas coréen dit que la couche de gestion est le premier point : qui la contrôle n'a pas besoin de compromettre tout le monde, seulement d'administrer tout le monde. Et une sauvegarde administrée depuis le même endroit n'est pas une sauvegarde mais une promesse qui casse au pire moment.

Ailleurs sur ce site : la Protection Avancée de Google, le Redmi Note 18 et la tentative russe contre des comptes Signal.

Aussi en arabe : النسخة العربية · et en anglais : English version.
