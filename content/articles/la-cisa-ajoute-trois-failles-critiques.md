---
title: "La CISA ajoute trois failles critiques de PingIDM et Azure API Management à sa liste des vulnérabilités exploitées"
date: "2026-12-06"
category: "Vulnérabilités"
slug: "la-cisa-ajoute-trois-failles-critiques"
summary: "L'agence américaine de cybersécurité et de sécurité des infrastructures (CISA) a ajouté vendredi trois failles affectant Ping Identity PingIDM (anciennement ForgeRock Identity Management) et Microsoft Azure API Management à son catalogue des vulnérabilités connues comme exploitées (KEV), donnant aux agences fédérales jusqu'au 7 décembre 2026 pour corriger, selon The Hacker News."
cover: "/assets/covers/la-cisa-ajoute-trois-failles-critiques.webp"
tags: ["Technologie", "Vulnérabilités"]
---

### Les trois failles

CVE-2026-80325, notée 9,3, se trouve dans PingIDM et permet à un utilisateur authentifié d'exécuter des scripts arbitraires sur le serveur via la validation d'objets de politique et de prendre le contrôle de l'application. CVE-2026-80326, également 9,3, permet à un utilisateur moins privilégié de contourner les contrôles d'accès au niveau des champs via la copie d'objets gérés et d'obtenir des privilèges élevés.

CVE-2026-139934, notée 9,8, se trouve dans Azure API Management. Elle permet à un attaquant distant non authentifié d'envoyer des requêtes conçues pour effectuer des opérations administratives, y compris la gestion des secrets. Elle n'affecte que le niveau APIM Classic ; les niveaux v2 et Consumption ne sont pas affectés.

### Ce que l'on sait de l'exploitation

Ni la CISA ni Ping Identity n'ont publié d'indicateurs de compromission, de détails sur les victimes ou d'attribution. Le chercheur en sécurité Bruno Mendes d'Ethiack est crédité d'avoir découvert et signalé les failles. La faille Azure a été ajoutée environ une semaine après que l'Autorité norvégienne de sécurité nationale (NSM) a déclaré qu'elle était utilisée contre des entreprises énergétiques norvégiennes. Microsoft dit avoir corrigé le problème côté plateforme le 19 novembre 2026, et il n'y a pas de mise à jour téléchargeable.

Mon avis : si vous exploitez PingIDM, vérifiez votre version et corrigez aujourd'hui. Si vous utilisez APIM Classic, confirmez l'état du correctif avec Microsoft et examinez les journaux des opérations administratives. Ce sont des systèmes d'identité et des passerelles API, et leur contrôle signifie les clés du réseau.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
