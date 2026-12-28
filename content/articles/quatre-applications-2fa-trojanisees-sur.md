---
title: "Quatre applications 2FA trojanisées sur le Microsoft Store cachaient des portes dérobées et ont infecté environ 220 victimes"
date: "2026-12-07"
category: "Vulnérabilités"
slug: "quatre-applications-2fa-trojanisees-sur"
summary: "Des chercheurs d'Unit 42 chez Palo Alto Networks ont découvert que quatre applications trojanisées publiées sur le Microsoft Store entre septembre et novembre 2026 cachaient des portes dérobées, selon SecurityOnline. Les chercheurs ont suivi 220 victimes actives avant que Microsoft ne retire les quatre applications."
cover: "/assets/covers/quatre-applications-2fa-trojanisees-sur.webp"
tags: ["Technologie", "Vulnérabilités"]
---

### Les applications et les deux vagues

Les applications sont 2FA Code Engine, Velora Auth, Vespera Auth et Ascalora. Les trois premières se faisaient passer pour des outils locaux d'authentification à deux facteurs, tandis qu'Ascalora se faisait passer pour un outil d'images. La campagne s'est déroulée en deux vagues : du 22 septembre au 15 octobre, un paquet Win32 nommé 2FA Code Engine utilisait un installateur tiers signé, et après son retrait, le groupe est passé à trois applications Electron.

### Comment elles fonctionnaient

Les applications de la deuxième vague fonctionnaient comme promis, affichant de vrais codes d'authentification ou des outils d'images comme couverture, tout en cachant du code malveillant dans une coque Electron de 182 Mo pour ralentir l'analyse. Les victimes arrivaient par des publicités ou des liens en recherchant « authenticator » et atterrissaient sur de vraies pages du Store.

Selon le tableau publié par le site, les capacités comprenaient l'évasion du bac à sable via la capacité runFullTrust, des vérifications d'antivirus, une exclusion de Defender pour le disque C:, une recherche de commande et contrôle via Telegram et des implants de réserve.

Mon avis : une signature Microsoft sur un fichier ne garantit pas que l'application est propre. Si vous avez installé l'une de ces quatre, traitez l'appareil comme compromis, changez vos mots de passe depuis un appareil sain, et ne comptez pas sur une application d'authentification d'un éditeur que vous ne connaissez pas.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
