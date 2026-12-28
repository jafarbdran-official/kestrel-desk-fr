---
title: "Singapour : 1,1 million de dossiers sortis par une application d'enquête, découverts quatre mois plus tard"
date: "2026-12-24"
category: "Fuites de données"
slug: "singapour-11-million-de-dossiers-sortis"
summary: "NHG Health et Synapxe, l'agence qui gère les systèmes informatiques de la santé publique à Singapour, ont indiqué dans un communiqué commun le jeudi 24 décembre 2026 que les données personnelles d'environ 1,1 million de personnes avaient été consultées sans autorisation via le système de gestion de la relation client du groupe."
cover: "/assets/covers/singapour-11-million-de-dossiers-sortis.webp"
tags: ["Technologie", "Fuites de données"]
---

Ont été atteints des noms, coordonnées, numéros d'identité nationale, âges et codes administratifs indiquant des maladies chroniques. Les dossiers médicaux, les données de cartes et les informations bancaires se trouvent dans des systèmes séparés et n'ont pas été touchés, selon le communiqué.

La découverte ne vient pas de l'intérieur du système de santé mais de l'observation des schémas. Un accès inhabituel a été signalé le 22 décembre lors d'un contrôle régulier des menaces, et l'analyse des journaux historiques a montré une activité suspecte remontant à août et septembre, avec des constats préliminaires de trois accès non autorisés durant ces deux mois.

Le point d'entrée n'était pas un portail de dossiers patients mais une application d'enquête de satisfaction exposée à internet et reliée au système. Le ministre de la Santé, Ong Ye Kung, a déclaré que la brèche était entrée par cette application, mise en service en juin et sans intrusion détectée depuis une mise à jour de sécurité en octobre.

La faiblesse tenait à un service d'un prestataire utilisé pour les enquêtes d'expérience client. Le ministre a cité NTT, Avanade, Microsoft, Sitecore et Vercel parmi les prestataires concernés. Cette dispersion fait partie du problème : plus les parties touchent une même application, plus il est lent d'établir à qui appartenait la faille exploitée.

Dans un détail technique qui explique l'écart entre l'activité et la découverte, le communiqué indique que l'accès a utilisé une clé de session détournée, ce qui rend plus difficile la distinction entre accès autorisé et non autorisé. Pour la surveillance, la session paraissait légitime, puisqu'elle l'était ; la différence tenait à qui se tenait derrière.

Le système touché est hébergé dans un cloud externe et physiquement séparé des systèmes cliniques critiques et des dossiers médicaux, ce qui explique que ces derniers soient restés hors de l'incident. La séparation physique ne protège pas ce que collecte la couche administrative : un nom, un numéro d'identité, un âge et un code de maladie chronique suffisent ensemble à construire un message d'hameçonnage convaincant.

Le ministre a indiqué qu'aucune preuve ne montrait pour l'instant que les données aient été altérées, corrompues, téléchargées ou extraites, qu'aucune demande de rançon n'avait été reçue et que l'incident ressemblait à une attaque opportuniste de plus utilisant des outils d'intelligence artificielle. Les premières vérifications n'ont pas montré de brèche similaire chez SingHealth ou NUHS.

L'incident a été signalé à l'agence de cybersécurité et à la commission de protection des données, une plainte a été déposée, le compte concerné désactivé et l'application d'enquête retirée. La veille, Singapour a relevé son niveau national d'alerte aux menaces cybernétiques à un état de vigilance renforcé après une recrudescence d'incidents.

Ce que montre l'affaire n'est pas la faiblesse d'un hôpital, mais que la couche qui collecte des données de patients à des fins administratives et d'enquêtes de satisfaction est la moins protégée et la plus cumulative. Le dossier est derrière un mur, l'application d'enquête fait face à internet, et les mêmes données se rejoignent au milieu. Qui porte les quatre mois entre août et le 22 décembre reste sans réponse.
