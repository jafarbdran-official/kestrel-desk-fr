---
title: "Le plugin de sauvegarde Acronis pour cPanel et Plesk frappé par une nouvelle faille zero-day déjà exploitée"
date: "2026-12-06"
category: "Vulnérabilités"
slug: "le-plugin-de-sauvegarde-acronis-pour"
summary: "Acronis a publié des correctifs d'urgence pour une faille de haute gravité dans son plugin de sauvegarde pour les panneaux d'hébergement cPanel et WHM, et dit que des attaquants l'ont exploitée avant qu'un correctif n'existe. L'agence américaine de cybersécurité CISA a ajouté la faille à son catalogue des vulnérabilités connues comme exploitées (KEV)."
cover: "/assets/covers/le-plugin-de-sauvegarde-acronis-pour.webp"
tags: ["Technologie", "Vulnérabilités"]
---

### La faille

Suivie comme CVE-2026-87887 avec un score CVSS de 7,5, c'est un problème d'autorisation incorrecte qui permet à un attaquant distant sans privilèges d'accéder à des informations sensibles. Selon SecurityWeek, elle ne nécessite aucune interaction utilisateur, sa complexité d'attaque est faible, et elle n'affecte ni l'intégrité ni la disponibilité. Acronis n'a pas publié de détails techniques. Il dit que l'exploitation a été observée dans des « attaques limitées et ciblées » contre le plugin cPanel et WHM.

### Qui est affecté et comment corriger

Le plugin cPanel et WHM est affecté avant la version 1.9.3.1031, de même que la version 1.9.4 jusqu'au build 1.9.4.1022. L'extension Plesk est affectée avant le build 1.8.12.659. Des correctifs existent pour la 1.9.3 et pour Plesk. Les utilisateurs de la 1.9.4 sont invités à rétrograder vers la 1.9.3 et à appliquer le correctif jusqu'à la publication d'un build corrigé. Les utilisateurs de Plesk qui ne voient pas la mise à jour dans le catalogue d'extensions doivent l'installer manuellement.

### Signes de compromission

Acronis recommande de vérifier les changements inattendus dans les plans de protection et les commandes pre ou post inconnues dans les options de sauvegarde. La CISA a fixé une échéance au 17 décembre pour les agences fédérales américaines et a exhorté tous les autres à corriger aussi.

C'est le deuxième zero-day qu'Acronis corrige dans le même plugin en environ trois mois. En septembre, il a corrigé CVE-2026-87886, une faille de permissions de fichiers non sécurisées menant à une élévation locale de privilèges.

Mon avis : les plugins de sauvegarde sur les serveurs d'hébergement touchent aux bases de données, aux boîtes mail et aux comptes de sites, donc une faille là mérite une action rapide même avec un score de seulement 7,5. Si vous exploitez un serveur avec ce plugin, vérifiez la version aujourd'hui et cherchez les changements dans les plans de protection avant de supposer que la mise à jour suffit.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
