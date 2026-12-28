---
title: "Un appel du « support informatique » : comment un intrus est entré dans le gouvernement de Nouvelle-Écosse"
date: "2026-12-18"
category: "Ransomware"
slug: "un-appel-du-support-informatique-comment-un-intrus-est"
summary: "Le 17 décembre, le gouvernement de la province canadienne de Nouvelle-Écosse a publié un communiqué indiquant qu'une partie non autorisée s'est fait passer pour du personnel de support informatique et a amené un employé du secteur public à cliquer sur un lien, obtenant l'accès à un système interne du gouvernement."
cover: "/assets/covers/un-appel-du-support-informatique-comment-un-intrus-est.webp"
tags: ["Technologie", "Ransomware"]
---

Le 17 décembre, le gouvernement de la province canadienne de Nouvelle-Écosse a publié un communiqué indiquant qu'une partie non autorisée s'est fait passer pour du personnel de support informatique et a amené un employé du secteur public à cliquer sur un lien, obtenant l'accès à un système interne du gouvernement. Le communiqué parle d'une erreur humaine, indique que les équipes de cybersécurité du gouvernement ont réagi, enquêté et contenu l'intrusion, et que la méthode utilisée pour obtenir l'accès a depuis été fermée.

Le communiqué dit que, selon l'enquête à ce jour, aucune information personnelle, y compris de santé, n'a été prise, et que les documents consultés étaient des données opérationnelles du gouvernement. Mais il ajoute que Nova Scotia Health et IWK Health travaillent avec le gouvernement et des spécialistes en cybersécurité pour déterminer si des informations de santé ont été consultées ou copiées, et que si l'enquête conclut à une compromission de données de santé personnelles, les personnes concernées seront prévenues au plus vite.

La phrase la plus importante concerne l'attaquant : « Des personnes se présentant comme représentant un groupe de rançongiciel ont contacté le gouvernement. La Province prend leurs affirmations au sérieux, et elles font partie de l'enquête. Le gouvernement ne négocie pas avec des acteurs de rançongiciel. » Le communiqué note que le ministère a travaillé avec le Centre canadien de cybersécurité et que l'incident a été signalé à la police régionale de Halifax.

Ce n'était pas un exploit zero-day ni une faille dans un programme. Quelqu'un a contacté un employé du gouvernement, a dit être du support informatique et l'a convaincu de cliquer sur un lien. La technique est l'usurpation du service d'assistance, et elle est parmi les plus efficaces au monde car elle ne vise pas un appareil mais une habitude : l'employé qui a appris à coopérer avec l'informatique, à ouvrir ce qu'elle envoie et à suivre les consignes.

Comme le gouvernement parle d'erreur humaine, le premier réflexe est de blâmer l'employé. Le blâme n'est pas une analyse. La bonne question est comment un extérieur a pu convaincre un employé qu'il était du support informatique. La réponse tient souvent à trois lacunes de procédure : pas de moyen standard de vérifier l'identité d'un appelant avant une demande, la permission qu'un lien externe ouvre une page de connexion interne, et une authentification insuffisante sur le compte atteint.

D'abord, vérifier l'identité avant le support. Toute organisation qui reçoit un appel du « support informatique » a besoin d'une procédure connue : un numéro interne pour rappeler, une référence de ticket, une demande d'authentificateur. La procédure doit être écrite et enseignée, pas improvisée par l'employé.

Ensuite, les liens qui ouvrent des pages de connexion. Quand un employé clique un lien qui ouvre une page de connexion ressemblant à celle de l'organisation, le mot de passe sort. La réponse n'est pas seulement « ne cliquez pas sur les liens » mais une connexion résistante au phishing : clés de sécurité physiques ou standards FIDO, qui n'envoient pas de secret qu'un site faux peut capturer.

Puis la séparation des réseaux. Le gouvernement dit que les données atteintes étaient opérationnelles et vérifie maintenant si des informations de santé ont été touchées. Cela implique que l'accès depuis un système administratif aux systèmes de santé n'est pas totalement coupé, ou pas encore compris. Dans tout gouvernement, il doit y avoir une frontière entre le réseau administratif et les systèmes de santé, franchie seulement avec des permissions précises et journalisées.

### Transparence : ce que le communiqué a bien fait et ce qui est venu tard

Le communiqué est bon sur un point : il sépare le connu de l'inconnu, ne dit pas « aucun risque » mais « aucune information personnelle prise selon l'enquête à ce jour », et explique ce qui se passera si la conclusion change. C'est la bonne manière de traiter un incident qui n'est pas terminé.

Mais il est arrivé le 17 décembre, et l'accès a eu lieu le 30 novembre. Dix-sept jours entre l'intrusion et le communiqué public. Une partie de ce temps est nécessaire au confinement et à l'enquête, mais une autre peut être réduite avec un court communiqué initial : un incident a eu lieu, nous travaillons, nous publierons ce que nous savons. Un citoyen qui lit cela dix-sept jours plus tard est en droit de demander ce qui s'est passé entre-temps.

### « Pas de négociation » : une décision correcte qui demande explication

Que le gouvernement dise ne pas négocier avec des acteurs de rançongiciel est une politique standard pour beaucoup d'organismes publics, et c'est logique : payer ne garantit pas la suppression et encourage les attaques ailleurs. Mais l'annoncer demande une explication d'accompagnement sur ce qui se passe à la place : y a-t-il un plan de reprise depuis les sauvegardes, combien de temps prendra la restauration des services, et les personnes potentiellement touchées ont-elles été prévenues à l'avance pour surveiller leurs comptes ?

Une question que le communiqué ne traite pas : le groupe qui a contacté le gouvernement a-t-il fourni une preuve qu'il est dans les systèmes ? L'affirmation d'un groupe de rançongiciel n'est pas une preuve, et le contact ne signifie pas que des données volées existent. Le gouvernement traite l'affirmation comme partie de l'enquête, ce qui est correct, mais le public doit comprendre que « un groupe de rançongiciel dit » n'est pas « des données ont été volées ».

### Ce que les organismes publics de la région devraient faire

La région traverse une vaste transformation numérique des services publics, et ce qui s'est passé en Nouvelle-Écosse se répète mot pour mot en arabe : quelqu'un appelle, dit être du support technique du ministère et demande à un employé d'ouvrir un lien pour mettre à jour ses données. Quatre étapes réduisent le risque : une procédure standard pour vérifier l'identité d'un appelant, des clés d'accès résistantes au phishing pour tout le personnel, des limites de permission claires entre systèmes administratifs et services sensibles, et un premier communiqué prêt à paraître sous 24 heures. Un État qui attend deux semaines pour dire que quelque chose s'est produit perd une confiance qu'il aurait gardée avec deux phrases.

Ailleurs sur ce site : la Protection Avancée de Google, le Redmi Note 18 et le Galaxy S26 Defence.

Aussi en arabe : النسخة العربية · et en anglais : English version.
