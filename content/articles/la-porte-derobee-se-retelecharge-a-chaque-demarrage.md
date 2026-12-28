---
title: "La porte dérobée se retélécharge à chaque démarrage : comment le routeur est devenu le pire appareil du réseau"
date: "2026-12-20"
category: "Vulnérabilités"
slug: "la-porte-derobee-se-retelecharge-a-chaque-demarrage"
summary: "Le 18 décembre, les laboratoires FortiGuard de Fortinet ont publié une analyse d'une campagne visant les passerelles DCN DCME-720 et les routeurs Tenda AC18. Ils l'ont observée en octobre contre des cibles au Vietnam, au Brésil, en Inde, en Afrique du Sud et en Indonésie, et les attaquants ont installé une porte dérobée nommée VShell, écrite en Go, selon l'analyse et la synthèse de la plateforme Defender Daily."
cover: "/assets/covers/la-porte-derobee-se-retelecharge-a-chaque-demarrage.webp"
tags: ["Technologie", "Vulnérabilités"]
---

L'idée technique qui distingue cette campagne n'est pas la porte dérobée, mais sa façon de rester. Selon l'analyse, un script nommé canary.sh télécharge la version adaptée au processeur de l'appareil, l'enregistre dans un fichier caché et l'exécute. Il ajoute ensuite une instruction au fichier rc.local du système, celui qui exécute ses commandes à chaque démarrage. La nouvelle instruction télécharge le script lui-même par TFTP chaque fois que l'appareil s'allume.

Cela signifie que redémarrer n'est pas un remède mais une étape du cycle d'infection. L'administrateur qui voit un appareil suspect et le redémarre pour revenir à un état propre offre à l'attaquant une nouvelle occasion de téléchargement. Le fichier qui porte l'instruction est petit, et l'instruction elle-même ne paraît pas étrange dans un appareil réseau, car les équipements anciens dépendent réellement de TFTP pour se mettre à jour et se configurer. C'est là la différence entre une porte dérobée ordinaire et une qui utilise les outils légitimes de l'appareil contre son propriétaire.

Les vulnérabilités exploitées sont connues, et c'est la deuxième leçon. La campagne a commencé par exploiter CVE-2025-9387 dans les passerelles DCN, puis est passée à CVE-2023-30135 dans les routeurs Tenda. La seconde mérite une pause, car selon Fortinet il s'agit de la même vulnérabilité enregistrée sous sept autres numéros dans de nombreux modèles Tenda. Autrement dit, l'organisation qui vérifie « ai-je corrigé ce numéro ? » peut répondre oui sans avoir corrigé la vulnérabilité, parce qu'elle porte huit noms.

Les fonctions de la porte dérobée décrivent ce que l'attaquant veut vraiment : un shell de commandes à distance, l'accès aux fichiers et le détournement du trafic HTTP, TCP et UDP vers des services du réseau interne. Du routeur, rien n'est volé : il sert de pont. Et c'est un emplacement idéal pour un pont : il connaît chaque réseau interne, personne ne surveille son trafic et personne ne lui demande où il va.

L'analyse indique que l'outil est chiffré et obscurci avec l'outil garble, qui masque les détails des programmes Go, que sa configuration est chiffrée en AES, et qu'il compte 27 commandes, dont l'exécution de commandes, la capture d'écran, le chargement de modules en mémoire, la modification d'horodatages, son effacement et l'envoi de données vers un stockage cloud. Cette liste n'est pas une liste de capacités mais de priorités : qui écrit 27 commandes investit du temps, et qui investit du temps compte rester.

Les secteurs visés, selon l'analyse, comprennent la technologie, la fabrication, la construction, l'administration, les fournisseurs de services de sécurité gérés, la santé, le transport, la logistique et l'agriculture. Cette répartition montre que la campagne n'était pas une attaque contre un secteur précis mais une recherche d'appareils exposés. Et les appareils exposés existent dans tous les secteurs, parce que tous achètent des routeurs bon marché et laissent leur panneau d'administration ouvert à internet.

Le groupe qui se croit à l'abri est l'organisation qui considère le routeur comme « une boîte du fournisseur d'accès ». Beaucoup de petites entreprises louent une ligne et reçoivent un appareil configuré par le fournisseur. Elles ne connaissent ni le mot de passe du panneau d'administration, ni l'obligation de le mettre à jour, ni son propriétaire. Quand l'appareil est infecté, personne dans l'entreprise ne sait qu'il s'agit de son appareil.

La décision dont un responsable réseau a besoin se résume en cinq étapes. La première : recenser les appareils présents en frontière qui ne sont pas d'un modèle connu dans un cycle de mise à jour, et déterminer qui est chargé de les mettre à jour. La deuxième : retirer les panneaux d'administration d'internet, une mesure qui freine la plupart de ces campagnes plus que n'importe quel correctif. La troisième : vérifier rc.local à la recherche de toute instruction qui télécharge un fichier par TFTP, car c'est la signature la plus nette de la campagne. La quatrième : ne pas accepter le redémarrage comme remède, mais remplacer l'appareil ou réinstaller son système depuis une copie propre. La cinquième : traiter les appareils qui ne reçoivent plus de mises à jour comme des appareils à remplacer, non comme des appareils à reporter. Et la sixième : bloquer les domaines et adresses des serveurs publiés par l'analyse, et l'inscrire dans la base de blocage avant de l'oublier, car la campagne ne s'arrête pas à un seul appareil.

Il y a une leçon sur la mesure. L'organisation qui compte ses vulnérabilités par numéros croira en avoir trois, alors qu'elle fait face à une seule portant huit noms. La bonne mesure n'est pas le nombre d'identifiants mais le nombre de produits qui ne reçoivent plus de mises à jour, car c'est la liste qui grandit toute seule.

Ce qui reste inconnu : le nombre d'appareils infectés, qui est derrière la campagne, si elle continue et si DCN ou Tenda ont publié une mise à jour. L'analyse ne dit rien de tout cela et se limite à citer les versions de micrologiciel qu'elle a vues attaquées. Ce qui est établi, c'est que des routeurs et des passerelles anciens sont devenus des ponts vers des réseaux internes, que la porte dérobée se retélécharge à chaque démarrage, et que qui possède un appareil sans mise à jour possède une faille sans fin.

Plus sur ce site : les 22 failles de la CISA, l'évasion du bac à sable de ServiceNow et la passerelle LiteLLM.

Aussi en arabe : النسخة العربية.
