---
title: "La campagne DevGating sur PyPI utilise les dépendances Python de la victime comme clé de déchiffrement"
date: "2026-12-08"
category: "Vulnérabilités"
slug: "devgating-pypi-campaign"
summary: "Les chercheurs d'Island Aidan Rivevo et Ofek Ronen ont documenté une campagne active sur le dépôt Python PyPI, nommée DevGating, qui opère depuis le 25 septembre 2026 en quatre vagues et huit paquets."
cover: "/assets/covers/devgating-pypi-campaign.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Le logiciel malveillant déduit la clé de déchiffrement du nom d'un module chargé avec la bibliothèque Requests dans l'environnement de la victime, et répartit sa charge sur deux paquets de comptes différents, si bien que l'examen d'un seul ne révèle rien. Le paquet de façade, mailreader, propose un analyseur d'e-mails qui fonctionne.

Après le déchiffrement, un fichier pth assure la persistance, et le code Python s'exécute depuis la mémoire sous Linux et est récupéré sur un site de point de terminaison. Une vague précédente avait diffusé un outil de contrôle à distance.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
