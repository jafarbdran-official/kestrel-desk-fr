---
title: "Microsoft alerte sur une faille zero-day dans Exchange Server exploitée via Outlook Web Access"
date: "2026-12-13"
category: "Vulnérabilités"
slug: "microsoft-alerte-sur-une-faille-zero-day-dans-exchange"
summary: "Dimanche, Microsoft a publié des mesures d'atténuation pour une faille zero-day critique d'Exchange Server exploitée dans des attaques contre les utilisateurs d'Outlook Web Access (OWA), selon BleepingComputer."
cover: "/assets/covers/microsoft-alerte-sur-une-faille-zero-day-dans-exchange.webp"
tags: ["Technologie", "Vulnérabilités"]
---

La vulnérabilité d'usurpation est référencée CVE-2026-145693 et touche Exchange Server Subscription Edition (SE). Des versions plus anciennes comme Exchange 2016 et 2019 sont également vulnérables, mais elles ne sont plus prises en charge et ne recevront pas de correctif de sécurité.

Microsoft indique qu'un attaquant peut l'exploiter en envoyant un courriel spécialement conçu. Si l'utilisateur l'ouvre dans Outlook Web Access et que certaines conditions d'interaction sont réunies, du JavaScript arbitraire s'exécute dans le contexte du navigateur. L'entreprise affirme que l'exploitation a été détectée.

Microsoft n'a pas encore publié de mise à jour de sécurité, mais indique que le service d'atténuation d'urgence Exchange (EEMS) appliquera l'atténuation automatiquement sur les serveurs Exchange SE. Le service s'exécute sur les serveurs de boîtes aux lettres et est activé automatiquement sur les serveurs ayant ce rôle. Les administrateurs qui ne peuvent pas l'utiliser, ou qui exploitent des environnements isolés du réseau, peuvent télécharger le dernier outil d'atténuation local Exchange (EOMT) et exécuter le script depuis une console de gestion Exchange avec des droits élevés.

L'entreprise souligne qu'il s'agit d'une atténuation d'urgence et non d'une mise à jour définitive, et qu'elle ne protège pas les sessions OWA ouvertes dans Internet Explorer ou dans Edge en mode Internet Explorer, car elles ne prennent pas en charge la politique de sécurité du contenu (CSP) sur laquelle repose la protection.

Son application pose des problèmes. La fonction d'impression du calendrier dans OWA peut ne pas fonctionner, les images intégrées peuvent ne pas s'afficher correctement dans le volet de lecture, l'ensemble d'intégrité OWACalendar.Proxy peut apparaître comme défaillant et déclencher des alertes dans les outils de supervision, et les calendriers publiés peuvent échouer avec l'erreur 500. Microsoft conseille d'ignorer ces alertes jusqu'à la publication du correctif.

L'atténuation est la même que celle utilisée pour CVE-2026-42897, une autre faille de type XSS exploitée comme zero-day et corrigée en juin. Shadowserver suit près de 5 000 serveurs Exchange exposés à internet et vulnérables aux attaques sur cette faille, surtout en Europe (2 148) et en Amérique du Nord (1 553). Sur les cinq dernières années, la CISA a classé 20 vulnérabilités Exchange comme activement exploitées, et 14 d'entre elles ont été utilisées par des groupes de rançongiciels.

Le correctif définitif n'est pas encore disponible, l'atténuation d'urgence est donc la seule ligne de défense. Quiconque exploite Exchange sur site devrait confirmer qu'EEMS est actif ou appliquer EOMT aujourd'hui, et quitter les versions non prises en charge lorsque c'est possible, car elles resteront sans correctif.

Traduction automatique de l'original ; non relue par un rédacteur humain. L'édition en arabe est la version de référence.
