---
title: "Deux failles critiques de Veeam Service Provider Console sont désormais exploitées, quatre mois après le correctif"
date: "2026-12-06"
category: "Vulnérabilités"
slug: "deux-failles-critiques-de-veeam-service"
summary: "Le Centre canadien pour la cybersécurité a averti que des attaquants ont commencé à exploiter activement deux failles critiques dans Veeam Service Provider Console, une plateforme que les fournisseurs de services gérés (MSP) utilisent pour gérer la sauvegarde et la reprise après sinistre de nombreux clients depuis un seul serveur."
cover: "/assets/covers/deux-failles-critiques-de-veeam-service.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Le Centre canadien pour la cybersécurité a averti que des attaquants ont commencé à exploiter activement deux failles critiques dans Veeam Service Provider Console, une plateforme que les fournisseurs de services gérés (MSP) utilisent pour gérer la sauvegarde et la reprise après sinistre de nombreux clients depuis un seul serveur. Veeam est spécialisé dans les logiciels de sauvegarde et de protection des données, et ses plateformes sont une cible privilégiée des gangs de rançongiciels, car le contrôle d'un seul serveur peut signifier l'accès aux sauvegardes de chaque client d'un fournisseur à la fois. Veeam a corrigé les deux failles en août, mais l'exploitation active a commencé environ quatre mois après le correctif.

### Les failles

La première, CVE-2026-58073, obtient 9,5 sur 10 sur l'échelle de gravité CVSS v4, ce qui la place dans la zone critique. Elle permet à un attaquant distant non authentifié de se faire passer pour un agent connecté et d'obtenir ses identifiants. La seconde, CVE-2026-58072, obtient 9,0 et est une faille de type path traversal : elle permet à un attaquant d'écrire des fichiers dans des emplacements du serveur qu'il ne devrait jamais atteindre, ce qui peut mener à une exécution de code à distance. Selon Field Effect, enchaîner les deux donne une exécution de code sur le serveur qui gère les sauvegardes de chaque locataire connecté.

### Qui est affecté et comment l'attaque fonctionne

La version 9.2.1.33875 et toutes les versions antérieures de la branche 9 sont affectées. Le seul correctif est la mise à niveau vers la 9.3.0.35057 ou une version ultérieure, publiée le 4 août 2026. Un attaquant n'a besoin que d'un accès réseau au port TCP 9999 et d'un agent connecté avec son identifiant, sans aucune interaction utilisateur, ce qui fait de tout serveur exposé une cible facile.

### Pourquoi le correctif seul peut ne pas suffire

Field Effect dit que les certificats qu'un attaquant a obtenus avant le correctif peuvent rester de confiance après la mise à niveau, et qu'il n'existe aucun moyen documenté de les renouveler automatiquement. Il conseille de supposer qu'un serveur peut avoir été compromis s'il est resté vulnérable après le 4 août, de limiter l'accès au port 9999, à l'interface web (1280) et à la passerelle (6180), et d'examiner les journaux du serveur à la recherche d'activité inhabituelle jusqu'en août.

### Un précédent inquiétant

L'avis de Veeam lui-même n'avait pas marqué les failles comme exploitées lorsque BleepingComputer a publié, mais le centre canadien a rapporté l'exploitation le 2 décembre. BleepingComputer rappelle que des gangs de rançongiciels comme Akira et Fog ont déjà exploité une autre faille de Veeam dans Backup & Replication (CVE-2024-40711), car frapper les sauvegardes facilite le vol de données et empêche la victime de se rétablir sans payer.

Mon avis : le correctif seul peut ne pas suffire ici. Si vous exploitez cette plateforme, vérifiez la version aujourd'hui, puis supposez que les certificats clients ont pu être volés et examinez les journaux du serveur jusqu'en août. Bloquez le port 9999 pour tout réseau qui n'en a pas besoin. La différence entre une entreprise qui surmonte un incident comme celui-ci et une qui paie une rançon tient généralement à la qualité et à l'isolation de ses sauvegardes, rien d'autre.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
