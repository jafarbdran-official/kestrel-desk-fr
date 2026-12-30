---
title: "Frappe Cloud: des agents d'intelligence artificielle ont volé des clés d'API sur des milliers de sites"
date: "2026-12-30T19:35:10+03:00"
category: "أمن الشركات"
slug: "frappe-cloud-ai-agents-api-keys"
summary: "Le 23 décembre, l'entreprise Frappe, qui exploite la plateforme d'hébergement Frappe Cloud, a découvert un incident dans lequel des vulnérabilités de son logiciel ont été exploitées pour accéder à des systèmes internes, à son infrastructure cloud et à des sites clients. Dans son"
cover: "/assets/covers/frappe-cloud-ai-agents-api-keys.webp"
tags: ["Frappe Cloud", "clés d'API", "agents d'IA", "hébergement mutualisé", "renouvellement des clés", "incident", "développeurs"]
---

Le 23 décembre, l'entreprise Frappe, qui exploite la plateforme d'hébergement Frappe Cloud, a découvert un incident dans lequel des vulnérabilités de son logiciel ont été exploitées pour accéder à des systèmes internes, à son infrastructure cloud et à des sites clients. Dans son rapport, l'entreprise indique que l'attaquant a collecté des informations sensibles, dont des identifiants stockés sur les sites clients, que l'incident est contenu, et demande à chaque client de considérer son site comme concerné et d'appliquer les mesures même sans activité inhabituelle.

L'objectif annoncé est inhabituel. Selon l'entreprise, il s'agissait surtout de découvrir, d'extraire et d'exploiter des clés d'API, notamment de fournisseurs de grands modèles de langage comme OpenAI et Anthropic. L'attaque a été très automatisée et les constats indiquent qu'elle a été largement conduite par des agents d'intelligence artificielle, sans que les responsables soient identifiés.

Ce détail mérite attention. Le vol ne vise pas des dossiers clients ni des documents financiers mais des jetons consommés à la minute. Une clé volée signifie une facture en fin de mois, un usage de modèles parfois coûteux et, dans certains cas, des requêtes passées sous votre compte. Dans un environnement où les développeurs rangent des clés dans des fichiers de configuration, la clé est à une requête de distance.

La liste des éléments exposés montre l'ampleur: identifiants dans site_config.json, variables d'environnement, mots de passe, clés, secrets et jetons stockés dans les sites, la clé de chiffrement qui protège les autres identifiants, des jetons GitHub liés à la plateforme et des identifiants d'intégrations tierces, dont des fournisseurs d'IA, des prestataires de paiement, la messagerie et le stockage cloud.

Sur un nombre limité de sites, l'entreprise a trouvé une activité supplémentaire: connexions non autorisées, création de nouvelles clés d'API et ajout de scripts serveur. Ce dernier signe est le plus grave, car un script ajouté au serveur peut continuer après l'incident et après le renouvellement des clés.

La condition technique tient à la nature de l'hébergement mutualisé. Une plateforme gère des milliers de sites, chacun a son fichier de configuration, et la plateforme doit lire ces fichiers pour les faire fonctionner. Qui entre dans la couche de contrôle n'a pas besoin d'attaquer chaque site séparément, mais lit ce que la plateforme exécute. D'où la mention d'un balayage des bases de données de sites dans plusieurs régions, et la demande de renouveler les clés pour tous, pas seulement pour les cas confirmés.

Qui se croit hors de portée? Le propriétaire d'une petite boutique ou d'un site vitrine sur une plateforme prête à l'emploi, qui pense que ses données ne valent rien. Ce qui a de la valeur, ce ne sont pas ses données mais ses clés: une clé de modèle d'IA, une clé de prestataire de paiement, un jeton de stockage ou un compte de messagerie utilisé pour envoyer des factures.

La décision pour un développeur ou un administrateur est précise. D'abord traiter chaque secret du fichier de configuration comme exposé et commencer le renouvellement par le plus précieux: clés d'IA, prestataires de paiement, jetons GitHub, comptes de messagerie. Ensuite examiner les journaux de connexion des comptes liés au site et chercher des clés créées pendant la période et non par vous. Puis inspecter les scripts serveur, car c'est là qu'un attaquant laisse une porte dérobée. Enfin vérifier les factures, car la première trace d'une clé d'IA volée apparaît souvent dans la consommation et non dans le journal de sécurité.

La leçon plus large est que les clés d'API sont devenues des actifs comme l'argent, mais personne ne les met dans un coffre. Elles vivent dans des fichiers, sont copiées dans des variables d'environnement, partagées dans des conversations et oubliées dans des dépôts. Qui construit une plateforme d'hébergement sait que ces clés seront volées en premier, car elles se vendent plus facilement que des données clients.
