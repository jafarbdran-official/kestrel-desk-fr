---
title: "Group-IB expose l'outillage de Patchwork et le logiciel malveillant BADNEWS utilisés contre des cibles gouvernementales et télécoms au Pakistan"
date: "2026-12-07"
category: "Vulnérabilités"
sections: ["Cyberguerre"]
slug: "group-ib-expose-loutillage-de-patchwork"
summary: "Des chercheurs de Group-IB ont trouvé deux répertoires ouverts gérés par Patchwork, un acteur de menace lié à l'Inde. Les fichiers montrent comment le groupe mène des attaques contre des réseaux gouvernementaux, de télécommunications et de fournisseurs d'accès à Internet au Pakistan et dans les pays voisins."
cover: "/assets/covers/group-ib-expose-loutillage-de-patchwork.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Des chercheurs de Group-IB ont trouvé deux répertoires ouverts gérés par Patchwork, un acteur de menace lié à l'Inde. Les fichiers montrent comment le groupe mène des attaques contre des réseaux gouvernementaux, de télécommunications et de fournisseurs d'accès à Internet au Pakistan et dans les pays voisins. Group-IB attribue l'activité à Patchwork avec une confiance élevée et dit n'avoir utilisé que des données publiques et n'avoir contourné aucun contrôle d'accès.

### Ce que contenaient les répertoires

Le premier contenait des centaines de scripts de reconnaissance, d'attaque d'identifiants et d'exploitation, plus des journaux, des captures de paquets et des paquets Android. Le second contenait deux listes de mots de passe visant une seule organisation pakistanaise. Plus de quatre mots de passe sur cinq étaient des variations du nom de l'organisation, ce qui pointe vers des devinettes prévisibles et non des identifiants divulgués.

Les opérateurs ont construit un service IMAP pirate pour capturer les identifiants Roundcube et un script pour forger des cookies de session Roundcube. Ils ont aussi ciblé Zimbra, Control Web Panel, GeoServer, des plugins WordPress et Cisco Smart Install. Group-IB n'a trouvé aucune preuve que les tentatives de falsification aient produit une session authentifiée, mais a confirmé que les opérateurs ont obtenu des données de configuration d'un appareil réseau et des données d'application de services exposés.

### Chaîne d'infection

Les e-mails de phishing proviennent de boîtes mail compromises et portent une archive RAR protégée par mot de passe contenant un fichier LNK malveillant. Le fichier exécute une commande PowerShell obscurcie qui affiche un PDF leurre, souvent un vrai document volé dans une boîte mail compromise, télécharge un exécutable légitime signé et une DLL malveillante, et crée une tâche planifiée qui s'exécute chaque minute sous des noms imitant les mises à jour de Google et de Microsoft.

La DLL déchiffre BADNEWS et l'exécute uniquement en mémoire. BADNEWS collecte le nom de l'ordinateur, le GUID de la machine, les détails du micrologiciel, l'IP publique et le pays, puis envoie des signaux en HTTPS POST. Il peut exécuter des commandes, lister des répertoires, téléverser et télécharger des fichiers, prendre des captures d'écran et enregistrer les frappes. Les serveurs C2 ont renvoyé des réponses vides pendant l'analyse, ce qui suggère que les opérateurs choisissent leurs victimes d'intérêt côté serveur.

### Recommandations

Group-IB conseille de bloquer les domaines et adresses IP publiés, de surveiller les tâches planifiées qui s'exécutent chaque minute depuis C:\Users\Public ou C:\Windows\Tasks, d'inspecter les archives protégées par mot de passe contenant des fichiers LNK, de corriger les serveurs de messagerie et appareils réseau exposés, et d'imposer l'authentification multifacteur contre le password spraying. Une référence dans les fichiers montre un intérêt pour une organisation et ne prouve pas une compromission.

Mon avis : la partie dangereuse est que l'appât s'appuie sur des boîtes mail compromises et de vrais documents volés, donc le message semble légitime. L'authentification multifacteur et des serveurs de messagerie corrigés ferment une grande partie de cette porte.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
