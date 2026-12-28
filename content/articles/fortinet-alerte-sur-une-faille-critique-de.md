---
title: "Fortinet alerte sur une faille critique de FortiManager exploitée activement, la CISA fixe une échéance au 13 décembre"
date: "2026-12-13"
category: "Vulnérabilités"
slug: "fortinet-alerte-sur-une-faille-critique-de"
summary: "Fortinet a averti ses clients que des attaquants exploitent une vulnérabilité critique de contournement d'authentification dans FortiManager et FortiAnalyzer, qui permet à un attaquant non authentifié d'exécuter du code ou des commandes via des requêtes HTTP ou HTTPS spécialement conçues. La faille est référencée CVE-2026-147577 et obtient une note de gravité de 9,6 sur 10, selon BleepingComputer le 10 décembre."
cover: "/assets/covers/fortinet-alerte-sur-une-faille-critique-de.webp"
tags: ["Technologie", "Vulnérabilités"]
---

L'Agence américaine de cybersécurité et de sécurité des infrastructures a ajouté la faille à son catalogue des vulnérabilités exploitées connues et a donné aux agences fédérales jusqu'au 13 décembre pour la corriger. La faille touche FortiManager et FortiAnalyzer dans les versions 7.6.8, 8.0.1 et 8.0.2, et des correctifs sont disponibles en 8.0.3 ou ultérieure et en 7.6.9 ou ultérieure. Fortinet indique qu'aucun correctif virtuel n'est disponible pour l'instant, ce qui signifie qu'un pare-feu en amont ne peut pas fermer la faille à la place de l'équipement.

Ce détail est le plus important de cet incident. FortiManager n'est pas un équipement ordinaire sur le réseau : c'est l'outil par lequel une organisation administre de façon centralisée des dizaines de pare-feux Fortinet, politiques, mises à jour, comptes et journaux de trafic. Celui qui franchit la connexion à son interface d'administration ne compromet pas un seul équipement mais atteint la clé qui ouvre tout le réseau, et peut modifier des politiques, créer des comptes ou désactiver des protections sans toucher directement un pare-feu.

Le correctif immédiat de Fortinet est la mise à jour vers les versions indiquées. Pour ceux qui ne peuvent pas mettre à jour maintenant, l'entreprise recommande de restreindre l'accès administratif à une liste d'adresses IP de confiance via des politiques locales, de configurer des hôtes de confiance pour tous les comptes administrateurs, ou de désactiver l'accès administratif en HTTP et HTTPS. Ensemble, ces mesures signifient une chose : garder l'interface d'administration invisible depuis internet, car si elle est visible, elle est une cible ouverte.

Il est utile de savoir que la faille a été découverte en interne par Theo Leleu, membre de l'équipe sécurité produits de Fortinet, selon l'entreprise. Les grands éditeurs trouvent beaucoup de leurs propres failles, mais ne devancent pas toujours les attaquants dans leur exploitation. La différence entre une découverte interne discrète et une découverte qui suit une exploitation, c'est la différence entre une mise à jour de routine et une crise.

Le plus dangereux dans ce type d'incident, c'est qu'il ne se voit pas. Les utilisateurs ne remarquent rien, les services tournent, les politiques semblent normales, parce qu'un attaquant qui contrôle l'outil d'administration peut dissimuler ses traces dans les journaux eux-mêmes. C'est pourquoi vérifier l'intégrité des équipements d'administration compte plus que toute autre mesure, et est en même temps plus difficile.

La leçon de fond est que la sécurité du réseau est désormais la sécurité des outils qui administrent le réseau. Une organisation peut acheter le meilleur pare-feu du marché et laisser la console d'administration qui le contrôle exposée derrière un seul mot de passe. C'est moins une erreur technique qu'une erreur de priorités : la protection se mesure à ce qui protège les outils, non à ce que les outils protègent.

Traduction automatique, non relue par un éditeur. La version arabe fait foi.
