---
title: "L’Arabie saoudite impose désormais le chiffrement résistant au quantique : ce que la suppression de P-256 signifie vraiment"
date: "2026-12-18"
category: "Vie privée"
slug: "l-arabie-saoudite-impose-desormais-le-chiffrement"
summary: "Le 13 décembre, l'Autorité nationale de cybersécurité d'Arabie saoudite a publié une version actualisée de ses normes nationales de cryptographie, un document de 52 pages qui remplace l'édition 2020 et fixe les exigences minimales de chiffrement que les entités nationales doivent respecter à des fins civiles et commerciales. Le document n'est pas un avis sur une faille ni un rapport d'incident."
cover: "/assets/covers/l-arabie-saoudite-impose-desormais-le-chiffrement.webp"
tags: ["Technologie", "Vie privée"]
---

Le 13 décembre, l'Autorité nationale de cybersécurité d'Arabie saoudite a publié une version actualisée de ses normes nationales de cryptographie, un document de 52 pages qui remplace l'édition 2020 et fixe les exigences minimales de chiffrement que les entités nationales doivent respecter à des fins civiles et commerciales. Le document n'est pas un avis sur une faille ni un rapport d'incident. Il change la règle elle-même : le chiffrement résistant au quantique est désormais une obligation, pas une option future.

Le même jour, l'Égypte a annoncé sa première stratégie nationale de technologie quantique pour 2027-2030 : au moins 30 pour cent des systèmes désignés du gouvernement et des infrastructures critiques devront fonctionner avec un chiffrement résistant au quantique d'ici fin 2030, avec une transition plus large jusqu'en 2035. Ensemble, les deux mouvements montrent que la région commence à traiter l'informatique quantique comme une affaire de réglementation et d'achats, non comme un sujet de conférence.

Quatre changements méritent explication, car chacun crée du travail d'ingénierie et non une mise à jour logicielle.

D'abord, le chiffrement résistant au quantique est obligatoire. Tout chiffrement doit être sûr face aux ordinateurs quantiques, via l'une de trois approches : algorithmes post-quantiques, clés pré-partagées ou distribution quantique de clés. Point crucial : les nouveaux algorithmes doivent être combinés à des algorithmes classiques approuvés dans une conception hybride ; ils ne peuvent pas simplement les remplacer.

Ensuite, des courbes très utilisées sont supprimées. Les normes effacent les courbes de 256 bits, dont P-256 et Curve25519, parmi les plus utilisées aujourd'hui sur internet et dans les applications, et le minimum devient les courbes de 384 bits.

Puis, les anciens algorithmes ne survivent que pour la compatibilité. Certains restent pour fonctionner avec les systèmes existants, le document indique qu'ils seront retirés dans de futures versions, et le niveau avancé ne les accepte pas.

Enfin, la distribution quantique de clés reçoit des exigences pour la première fois : conformité à des normes internationales reconnues, déploiement hybride avec des algorithmes post-quantiques, un mécanisme de validation indépendant et une surveillance continue pour détecter les interférences sur le canal. Tous les certificats numériques doivent être signés avec des algorithmes résistants au quantique, avec une validité maximale de deux ans pour les certificats finaux au niveau de base et d'un an au niveau avancé.

Ce qui rend cela urgent plutôt qu'académique, c'est ce que le secteur appelle récolter maintenant, déchiffrer plus tard. Un attaquant capable d'intercepter du trafic chiffré aujourd'hui n'a pas besoin de le casser aujourd'hui ; il peut le stocker jusqu'à ce que les ordinateurs quantiques le puissent. Les données conservées des années sont exposées : dossiers de santé, fichiers d'identité, secrets d'État, journaux d'infrastructure, contrats confidentiels pendant une décennie. Si la vie du secret est plus longue que celle de la protection, attendre n'est pas une option.

Pour être clair : les ordinateurs quantiques capables de casser le chiffrement actuel à grande échelle n'existent pas encore. Mais les normes des nouveaux algorithmes ont été publiées en 2024, et migrer prend des années car le chiffrement n'est pas un programme. C'est une couche présente partout : connexions web, réseaux privés, certificats, dispositifs de signature, cartes d'identité, objets connectés et signature de code.

### Ce que supprimer P-256 et 25519 signifie en pratique

Ces deux courbes sont la colonne vertébrale des communications sécurisées aujourd'hui. Quand une norme nationale les supprime, ce n'est pas un site qui est touché mais tout ce qui en dépend : réseaux privés virtuels, authentification entre services, identité des appareils, certificats internes, applications qui appellent leurs serveurs. Passer à des courbes de 384 bits signifie des certificats plus gros, plus de calcul, et peut-être des problèmes de performance sur les petits appareils et dans les tailles de paquets.

C'est pourquoi les normes ont choisi la conception hybride plutôt que le remplacement direct : faire tourner l'algorithme classique et le post-quantique ensemble pour que le système ne s'effondre pas si l'un casse. Le prix est de l'ingénierie : clés plus grandes, certificats plus longs, plus de temps de calcul et des tests de compatibilité avec les anciens systèmes. Le bénéfice est que la migration devient progressive et corrigeable, au lieu d'un seul jour où les services cassent.

### Des durées de certificat plus courtes imposent l'automatisation

Réduire la validité des certificats finaux à deux ans au niveau de base et un an au niveau avancé n'est pas une petite ligne technique. Les certificats gérés à la main expirent toujours au pire moment, et beaucoup d'incidents majeurs de ces dernières années ont été causés par un certificat expiré plutôt que par une intrusion. Des durées plus courtes obligent chaque organisation à automatiser l'émission, le renouvellement et la surveillance. Ceux qui ne le feront pas paieront en pannes.

### Deux instruments différents : réglementation saoudienne, stratégie égyptienne

L'Arabie saoudite a utilisé une réglementation contraignante : des normes que les entités nationales doivent suivre, avec deux niveaux, une base équivalente à 128 bits et un niveau avancé équivalent à 256, chaque entité choisissant selon la sensibilité de ses données. L'Égypte a utilisé la stratégie et les achats : des objectifs datés, une évaluation nationale du risque quantique la première année, une feuille de route et un fichier d'algorithmes approuvés, et un inventaire du chiffrement dans au moins 80 pour cent des entités gouvernementales et institutions stratégiques d'ici la fin de la troisième année. Surtout, le volet égyptien inclut une condition d'achat : les futurs achats TIC du gouvernement exigeront l'agilité cryptographique, la capacité de changer le chiffrement sans reconstruire le système, des voies de transition approuvées et des mises à jour sûres, prévues dès le départ pour 75 pour cent des nouveaux systèmes et achats stratégiques du gouvernement.

Ensemble, les deux changent la relation entre un organisme public et son fournisseur. La question n'est plus « votre système utilise-t-il un chiffrement fort ? » mais « pouvez-vous changer le chiffrement de votre système dans deux ans sans le remplacer ? ». Un fournisseur qui a construit sur un seul algorithme figé dans le produit devient un problème pour l'entité qui l'a acheté.

Cinq étapes, les mêmes à Riyad, au Caire, à Dubaï et à Amman. D'abord inventorier le chiffrement en pratique : algorithmes, courbes, clés et certificats dans chaque système et application, car la plupart des organisations ne savent pas ce qu'elles ont. Ensuite classer les données par durée de vie : un secret qui dure vingt ans a besoin d'une autre protection qu'une session de navigation. Puis commencer par les systèmes qui utilisent les courbes supprimées, car ils sont les plus proches de la non-conformité. Ensuite tester la performance avant le déploiement, car les grandes clés montrent leurs problèmes sur les petits appareils et les réseaux étroits. Enfin écrire l'agilité cryptographique dans chaque nouveau contrat, car la vraie migration se fait dans le contrat, pas dans l'annonce.

La leçon régionale est que l'informatique quantique n'est plus un sujet de laboratoire universitaire. C'est une clause dans des normes contraignantes et une ligne dans les appels d'offres publics. Une organisation qui attend que les ordinateurs quantiques soient prêts aura signé des contrats sur des algorithmes qu'elle ne peut pas changer, et paiera tout le coût de la migration d'un coup.

Ailleurs sur ce site : la Protection Avancée de Google, le Redmi Note 18 et le Galaxy S26 Defence.

Aussi en arabe : النسخة العربية · et en anglais : English version.
