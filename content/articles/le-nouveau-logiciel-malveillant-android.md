---
title: "Le nouveau logiciel malveillant Android TZRat diffuse l'écran des victimes sans aucune notification"
date: "2026-12-07"
category: "Vulnérabilités"
slug: "le-nouveau-logiciel-malveillant-android"
summary: "ESET a divulgué un cheval de Troie d'accès à distance Android nouvellement identifié, nommé TZRat, capable de retransmettre l'écran de l'appareil d'une victime aux attaquants en temps réel, sans invite d'autorisation de partage d'écran ni indicateur dans la barre d'état, selon le ThaiCERT de Thaïlande."
cover: "/assets/covers/le-nouveau-logiciel-malveillant-android.webp"
tags: ["Technologie", "Vulnérabilités"]
---

### Ce qui est nouveau

C'est le premier logiciel malveillant Android signalé connu pour abuser de scrcpy, un outil légitime d'affichage et de contrôle d'appareils Android. Il s'appuie sur les services d'accessibilité et la fonctionnalité Android Debug Bridge (ADB). Il a été observé se faisant passer pour Google Chrome, avec des infections en Roumanie et aux Émirats arabes unis depuis fin septembre 2026.

### Ce qu'il fait

Il prend en charge plus de 100 commandes, dont le vol de mots de passe d'applications, de codes PIN et de schémas de déverrouillage, l'enregistrement des frappes, l'affichage de superpositions de phishing sur des applications légitimes, l'accès à la caméra et au microphone, le suivi de la localisation et l'interférence avec les tentatives de désinstallation.

### Protection

ESET a partagé ses conclusions avec Google, qui a dit que Google Play Protect détecte et bloque toutes les versions connues. Les utilisateurs devraient éviter d'installer des fichiers APK provenant de sources non fiables, examiner les autorisations, en particulier les services d'accessibilité, désactiver le débogage sans fil quand il n'est pas nécessaire et garder Play Protect activé.

Mon avis : sans aucune notification, la seule défense est de ne jamais accorder l'accès à l'accessibilité à une application que vous ne connaissez pas. Si un « navigateur » installé depuis un fichier hors du magasin demande cette autorisation, refusez.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
