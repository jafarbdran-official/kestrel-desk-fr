---
title: "GL.iNet admet avoir utilisé des shells inversés sur les routeurs de clients pendant la réponse à une faille"
date: "2026-12-07"
category: "Vulnérabilités"
slug: "glinet-admet-avoir-utilise-des-shells"
summary: "GL.iNet a confirmé avoir ouvert des connexions en shell inversé vers des routeurs de clients en répondant à une faille de sécurité de novembre, en utilisant une adresse IP que des chercheurs avaient précédemment signalée comme suspecte, selon BleepingComputer."
cover: "/assets/covers/glinet-admet-avoir-utilise-des-shells.webp"
tags: ["Technologie", "Vulnérabilités"]
---

### Contexte

En novembre, des pirates ont exploité une faille dans la plateforme de gestion à distance GoodCloud pour infecter des routeurs de clients et des appareils KVM avec un logiciel malveillant sur mesure. Des clients et des chercheurs ont trouvé des infections et des shells inversés au niveau root vers 170.39.226.219, que l'on croyait appartenir aux attaquants.

Des chercheurs de RemoteToHome Consulting ont signalé une activité suspecte sur 152 des 183 routeurs qu'ils ont examinés, dont 24 avec des shells inversés au niveau root, 47 avec une porte dérobée persistante plus ancienne et 81 avec des preuves d'exécution de commandes à distance.

### L'aveu de l'entreprise

Dans une mise à jour du 4 décembre, GL.iNet a dit que les connexions vers la même adresse entre le 20 novembre à 19h13 UTC et le 21 novembre à 12h57 UTC, y compris des shells inversés, faisaient partie de sa propre enquête et remédiation, et que le port 5088 était utilisé pour la réparation des appareils. Elle a reconnu que ces connexions pouvaient avoir déclenché des alertes de sécurité.

La divulgation soulève des questions sur la manière dont l'entreprise a atteint à distance des appareils appartenant à des clients, sur le fait que les utilisateurs l'aient autorisée et sur le fait qu'elle ait exposé les appareils à un risque supplémentaire.

Mon avis : même si l'objectif était la réparation, un accès au niveau root sans consentement clair affaiblit la confiance. Les propriétaires de ces appareils devraient vérifier leurs journaux et mettre à jour leur micrologiciel.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
