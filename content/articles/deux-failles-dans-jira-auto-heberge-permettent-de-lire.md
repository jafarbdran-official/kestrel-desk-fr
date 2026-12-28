---
title: "Deux failles dans Jira auto-hébergé permettent de lire des fichiers sans se connecter, des tentatives d'exploitation sont en cours et 332 serveurs sont exposés"
date: "2026-12-13"
category: "Vulnérabilités"
slug: "deux-failles-dans-jira-auto-heberge-permettent-de-lire"
summary: "Deux failles dans la version de Jira que les organisations installent sur leurs propres serveurs font l'objet de tentatives d'exploitation actives et permettent à un attaquant non authentifié de lire des fichiers protégés au sein de l'application de gestion de projets."
cover: "/assets/covers/deux-failles-dans-jira-auto-heberge-permettent-de-lire.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Deux failles dans la version de Jira que les organisations installent sur leurs propres serveurs font l'objet de tentatives d'exploitation actives et permettent à un attaquant non authentifié de lire des fichiers protégés au sein de l'application de gestion de projets. Les failles sont référencées CVE-2026-21606 et CVE-2026-21607, chacune notée 8,7 sur 10 selon CVSS version 4, selon SecurityOnline et CyberPlux, citant des avis officiels.

Les organisations font tourner Jira sur leurs propres serveurs parce qu'elles veulent garder la maîtrise de leurs données, et souvent parce que l'application est liée à des systèmes internes. Les fichiers lisibles par ce type de faille ne sont pas des images ni des documents anodins, mais des fichiers de configuration dans le répertoire WEB-INF, qui contiennent souvent des secrets d'administration comme des identifiants d'un système d'authentification unique. Horizon3 a soulevé ce point dans son analyse, et c'est ce qui transforme une faille de lecture de fichiers en faille pour tout le réseau : le fichier lu vous remet une clé vers ailleurs.

Atlassian a publié des correctifs le 17 novembre, et les versions corrigées sont 10.3.27 et 11.3.13 ou ultérieures. Corriger ne suffit pas, car beaucoup d'équipes techniques repoussent la mise à jour des outils de gestion de projets : l'application fonctionne, personne ne se plaint, et une mise à jour ressemble à un risque opérationnel à un moment chargé.

Le coût du retard s'est vu vite. Le Centre canadien de cybersécurité a mis à jour l'avis AV26-1166 le 7 décembre pour signaler que des signalements ouverts indiquent des tentatives d'exploitation contre les deux failles. Le 6 décembre, Shadowserver a trouvé 332 adresses IP de serveurs Jira non corrigés encore exposés à internet, menées par les États-Unis, l'Iran et l'Allemagne, et a aussi observé des tentatives d'exploitation en direct sur ses pots de miel.

Une question mérite qu'on s'y arrête : pourquoi les outils de gestion de projets sont-ils exposés à internet ? Dans la plupart des organisations, un employé n'a pas besoin d'atteindre Jira depuis n'importe où dans le monde, mais depuis un bureau ou via un réseau privé. L'ouvrir à tous a été une décision prise une fois pour des raisons opérationnelles et jamais réexaminée. La faille actuelle rend le coût de cette décision visible.

Les étapes pratiques sont claires : mettre à jour vers 10.3.27 ou 11.3.13 ou ultérieure, restreindre l'accès au serveur au réseau interne ou à un réseau privé, et considérer que les secrets des fichiers de configuration ont pu être lus si le serveur était exposé et non corrigé, ce qui implique de changer les identifiants liés à l'authentification unique, de renouveler les clés secrètes et d'examiner les journaux d'accès à la recherche de requêtes aux chemins inhabituels.

La leçon de fond est que les outils de travail internes sont devenus des cibles à part entière. Jira n'est pas un système critique comme une banque, mais il sait sur quoi travaillent les équipes, qui travaille avec qui, et contient parfois des notes et des pièces jointes qui n'auraient jamais dû être publiées. Qui lit ce tableau peut planifier l'attaque suivante avec précision et choisir le message que l'ingénieur responsable du serveur ouvrira.

Traduction automatique, non relue par un éditeur. La version arabe fait foi.
