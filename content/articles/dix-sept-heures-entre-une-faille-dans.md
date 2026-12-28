---
title: "Dix-sept heures entre une faille dans un outil de compilation et les bases de données clients : ce qui s'est passé dans ScyllaDB Cloud"
date: "2026-12-24"
category: "Sécurité des entreprises"
slug: "dix-sept-heures-entre-une-faille-dans"
summary: "Entre le 16 et le 19 décembre 2026, un attaquant est entré dans les environnements de développement, d'intégration continue et de production de la plateforme ScyllaDB Cloud, a atteint les mots de passe de bases de données clients qui y étaient stockés et a lu des données de plusieurs d'entre elles."
cover: "/assets/covers/dix-sept-heures-entre-une-faille-dans.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

Entre le 16 et le 19 décembre 2026, un attaquant est entré dans les environnements de développement, d'intégration continue et de production de la plateforme ScyllaDB Cloud, a atteint les mots de passe de bases de données clients qui y étaient stockés et a lu des données de plusieurs d'entre elles. Le bilan publié : onze clients touchés, une exfiltration observée sur un petit ensemble de clusters, aucune preuve de modification des données.

L'entrée n'était pas une faille de la base de données mais d'un service interne de supervision. Selon NebuSec, la société qui a enquêté, l'attaquant a exploité une faille de falsification de requêtes côté serveur (SSRF) dans un point d'accès exposé à internet d'un service de supervision de compilation, en a tiré un jeton d'administrateur Jenkins, puis a extrait de ce jeton toutes les identifiants stockés.

Auparavant, il avait tenté la voie la plus simple : des tentatives de connexion à des services tiers utilisés par l'entreprise, dont son CRM, sa plateforme de support et son fournisseur d'authentification unique. Elles ont échoué, ce qui a poussé l'intrusion vers le service interne, le type de composant souvent moins surveillé parce qu'on le croit à l'intérieur.

Depuis le jeton Jenkins, l'attaquant s'est déplacé latéralement, a cloné des dépôts GitHub privés et atteint le plan de contrôle de production en 17 heures. Là se trouvaient les mots de passe de bases de données des clusters clients, la clé qui ouvre les données.

Comme les clusters ScyllaDB n'acceptent que les connexions d'adresses approuvées, la lecture n'était pas immédiate. L'attaquant a ajouté des règles de pare-feu n'autorisant que ses propres serveurs, cluster par cluster. Le contrôle a fonctionné exactement comme prévu ; l'attaquant se tenait à l'intérieur du dispositif.

L'incident a été découvert le 18 décembre, lorsque l'entreprise a remarqué les nouvelles règles dans le compte cloud d'un client. Elle a désactivé la clé de production utilisée, bloqué ses adresses et retiré les accès, les règles et les identifiants pris dans Jenkins.

Le 19 décembre, l'attaquant est revenu, avec des identifiants retirés de Jenkins mais jamais révoqués ailleurs. Ce détail est la leçon principale : retirer un identifiant du système où il a été volé n'est pas le révoquer. ScyllaDB a mené une seconde vague de confinement et fait tourner les secrets du plan de contrôle, des services, les mots de passe SSH, les identifiants des utilisateurs de la plateforme, des bases de données, du CRM et du support, ainsi que les machines virtuelles des nœuds.

Le 20 décembre, l'entreprise a redéployé une version corrigée de l'hôte de supervision, retiré d'internet, et indiqué que seul Scylla Cloud était touché et qu'aucun fichier de version n'avait été altéré. Le 21 décembre, NebuSec a confirmé que l'utilisateur IAM de porte dérobée créé par l'attaquant était neutralisé, sa seule clé inactive et des politiques de refus total appliquées.

Ce qui a été atteint dépasse largement les données clients : identifiants, code source privé, mots de passe et secrets de clients, clés de production, fichiers d'état Terraform, données métier et jetons d'intégration continue. Une telle prise signifie que l'incident ne se clôt pas en changeant un mot de passe, mais en passant en revue tout ce que ce jeton pouvait toucher.

Deuxième leçon : interne n'est pas une propriété de sécurité. Le service de supervision n'était pas destiné au public, mais l'un de ses points était accessible, et cela a suffi. La plupart des grandes intrusions récentes n'ont pas commencé à la porte que tout le monde garde, mais dans un petit outil installé pour surveiller autre chose.

Troisième leçon, pour les clients. Le conseil de l'entreprise était précis : faire tourner les identifiants de toutes les bases de données, revoir leur usage depuis le 16 décembre, retirer les adresses IP inconnues des listes autorisées et supprimer toute permission, rôle ou utilisateur que le client n'a pas créé lui-même.

L'affaire laisse une meilleure question que celle de savoir si un prestataire a été compromis : jusqu'où la faille pouvait-elle aller. Un fournisseur de bases de données cloud ne détient ni registres civils ni numéros de cartes, mais il détient ce qui ouvre les données de ses clients : mots de passe, clés et fichiers d'état. C'est le prix réel de toute plateforme exploitée par un autre.
