---
title: "Les numéros de build de Windows 11 dépassent 9999 et peuvent rendre des PC à jour « non conformes » dans Intune"
date: "2026-12-08"
category: "Vulnérabilités"
slug: "windows-11-build-9999-intune"
summary: "Des PC Windows 11 à jour peuvent être classés non conformes ou se voir refuser l'accès aux ressources de l'entreprise si les administrateurs ont défini des stratégies Intune avec un numéro de révision à quatre chiffres, selon The Register."
cover: "/assets/covers/windows-11-build-9999-intune.webp"
tags: ["Technologie", "Vulnérabilités"]
---

La mise à jour de sécurité de novembre pour la version 26H2 est arrivée au build 26300.9974, et la mise à jour facultative à 26300.10075. Le problème apparaît quand des stratégies de conformité ou des restrictions d'inscription fixent un maximum se terminant par 9999. Les filtres, scripts, groupes dynamiques et rapports qui supposent quatre chiffres peuvent aussi être touchés.

Microsoft dit qu'Intune accepte des valeurs jusqu'à 65535, et que les administrateurs doivent revoir et ajuster les limites. Les prochaines mises à jour du Patch Tuesday paraissent le 8 décembre.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
