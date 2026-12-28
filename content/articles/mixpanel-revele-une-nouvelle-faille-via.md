---
title: "Mixpanel révèle une nouvelle faille via une vulnérabilité dans un logiciel open source tiers"
date: "2026-12-07"
category: "Fuites de données"
slug: "mixpanel-revele-une-nouvelle-faille-via"
summary: "La plateforme d'analyse Mixpanel a divulgué un nouvel incident de sécurité dans lequel des attaquants ont exploité une vulnérabilité dans un logiciel open source tiers pour obtenir un accès non autorisé à ses systèmes, selon BleepingComputer. Dans une mise à jour de sécurité vendredi, l'entreprise a dit que l'incident avait commencé plus tôt cette semaine et avait affecté une partie de ses clients."
cover: "/assets/covers/mixpanel-revele-une-nouvelle-faille-via.webp"
tags: ["Technologie", "Fuites de données"]
---

### Ce que l'entreprise a fait

Mixpanel a corrigé la faille, bloqué les attaquants, déconnecté tous les utilisateurs et renouvelé les identifiants internes par précaution. Elle a également désactivé l'authentification par secret d'API de projet pour ses API d'exportation et de requête, qui n'acceptent désormais que les comptes de service, révoqué l'accès des applications tierces connectées via OAuth et purgé le contenu en cache.

### Ce qui n'est pas connu

L'entreprise n'a nommé ni la vulnérabilité, ni le nombre de clients affectés, ni les données exposées, et a refusé de répondre aux questions de BleepingComputer. Elle dit avoir notifié les clients affectés directement et les avoir avertis contre les e-mails de phishing demandant des identifiants ou des paiements.

L'incident survient un peu plus d'un an après une faille précédente en novembre 2025, qui avait suivi une attaque de phishing par SMS et affecté des entreprises comme OpenAI et CoinTracker.

Mon avis : les clients de la plateforme devraient renouveler leurs clés d'API et leurs secrets d'intégration et examiner les applications connectées via OAuth, même sans avis direct.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
