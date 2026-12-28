---
title: "7,4 millions de dossiers chez Goldwin : le point faible était le pont, pas la vitrine"
date: "2026-12-17"
category: "Sécurité des entreprises"
slug: "7-4-millions-de-dossiers-chez-goldwin-le-point-faible"
summary: "Tard le 4 décembre, Goldwin, la société japonaise derrière The North Face, Helly Hansen et Canterbury au Japon, a détecté un accès non autorisé à son système de commerce en ligne. Avant l'aube du 5 décembre, elle a coupé l'accès externe et arrêté les services."
cover: "/assets/covers/7-4-millions-de-dossiers-chez-goldwin-le-point-faible.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

Tard le 4 décembre, Goldwin, la société japonaise derrière The North Face, Helly Hansen et Canterbury au Japon, a détecté un accès non autorisé à son système de commerce en ligne. Avant l'aube du 5 décembre, elle a coupé l'accès externe et arrêté les services. Le 11 décembre, des enquêteurs externes ont conclu que des données clients avaient été extraites de la base et qu'une partie avait probablement quitté le réseau. Le 16 décembre, l'entreprise a publié son troisième rapport : jusqu'à 7 443 198 dossiers, le point d'entrée étant le système qui échange des données entre la boutique en ligne et les systèmes externes.

### Le pont, pas la vitrine

C'est la constatation technique importante, et elle se répète d'incident en incident. La surface que voit un client est généralement durcie, avec pare-feu, supervision et mises à jour. La couche d'intégration qui relie la boutique à l'entrepôt, au programme de fidélité, aux paiements et aux livraisons tourne derrière avec de larges droits, sans que personne ne regarde, et avec des journaux minces. Un attaquant n'a pas besoin de forcer la vitrine si une porte dérobée y est câblée.

Goldwin a nommé cette couche comme cause : le système gérant l'échange de données entre sa plateforme de commerce en ligne et les systèmes extérieurs. Elle n'a pas nommé de vulnérabilité précise, ce qui laisse ouverte la question de l'entrée. Identifiants volés, compte de service non protégé ou API sans authentification suffisante correspondent tous à la description.

### Le chiffre n'est pas le nombre de personnes

Les données susceptibles d'avoir fuité : noms avec leur lecture en kana, adresses, téléphones, adresses électroniques, dates de naissance, sexe, identifiants de membre, identifiants de connexion, mots de passe hachés, dates et montants de commandes, et les quatre derniers chiffres des cartes de certains clients. L'entreprise affirme que les numéros complets, les dates d'expiration et les codes de sécurité n'ont pas été concernés.

La portée dépasse les acheteurs actuels. Elle couvre quiconque a acheté un jour, y compris ceux qui ont fermé leur compte, et elle couvre les adresses de livraison, ce qui signifie que des personnes jamais inscrites sont aussi touchées. Le chiffre de 7,44 millions compte des dossiers, pas des personnes, et l'entreprise le dit explicitement. La différence n'est pas cosmétique : le nombre de personnes décide qui reçoit une lettre et qui doit surveiller un compte.

### Ce qui reste dangereux sans carte complète

L'absence de numéros complets réduit le risque de fraude au paiement direct, mais ne l'élimine pas. Un nom en écriture japonaise avec une adresse exacte, une date de naissance et un téléphone suffit à une usurpation convaincante au Japon, où ces champs servent à vérifier les clients chez les banques et les commerçants. Ajoutez l'identifiant de connexion et le mot de passe haché, et l'incident devient aussi un problème de réutilisation des mots de passe, si le hachage est ancien ou sans sel. L'entreprise n'a pas dit lequel.

La question du hachage n'est pas un détail. Un mot de passe haché avec un algorithme rapide et ancien comme MD5 ou SHA-1 tombe en quelques heures sur du matériel moderne, surtout s'il est court. bcrypt ou Argon2 rendent le cassage coûteux. L'entreprise ne nomme pas l'algorithme, et c'est précisément ce qui décide si les clients doivent changer leur mot de passe partout où ils l'ont réutilisé.

### Treize jours hors ligne

La chronologie raconte la moitié de l'histoire. Détection le 4 décembre, endiguement le 5, évaluation des enquêteurs le 11, troisième rapport le 16, et la boutique de retour à 10h00 le 17. Treize jours sans vente en ligne pendant le plus grand mois d'achats de l'année, avec d'autres services suspendus : réservations en boutique, commandes d'impression personnalisée, écrans d'affichage en magasin et une partie des applications des quatre marques.

Cela expose le coût d'une conception courante : une seule identité client au service de quatre marques. Efficace à construire et concentrant le risque. Une seule défaillance dans la couche partagée a arrêté les connexions chez The North Face, Helly Hansen, Neutralworks et Canterbury en même temps.

La réponse a été rapide au début et lente à la fin. Détecter à dix heures du soir et endiguer avant l'aube, c'est quelques heures, ce qui est bien. Confirmer l'extraction a pris six jours, et revenir à la vente treize. C'est normal en informatique forensique, qui doit reconstituer ce qui s'est passé avant l'endiguement, mais cela signifie aussi que chaque jour supplémentaire est facturé au commerçant et non à l'attaquant.

### Ce que l'entreprise a bien fait et ce qui manque

Goldwin a publié trois rapports en dix jours, avec dates et causes, a dit ce qui n'a pas été pris en plus de ce qui l'a été, et a déclaré qu'elle ne demandera pas de données de compte, de données de carte ni de code PIN par téléphone ou courriel. C'est un standard de divulgation meilleur que celui de beaucoup d'entreprises.

Trois questions demeurent. Premièrement, combien de personnes plutôt que combien de dossiers. Deuxièmement, si les mots de passe hachés sont suffisamment salés pour résister au cassage. Troisièmement, si les autres systèmes d'intégration ont été revus ou si seule la porte utilisée par l'attaquant a été fermée.

Ajoutez la question de la notification. En pratique, les grandes entreprises japonaises préfèrent la divulgation volontaire précoce, car le retard devient une histoire plus grande. Goldwin l'a fait, mais n'a pas encore dit comment les lettres atteindront quelqu'un qui a acheté une fois il y a des années et n'est plus client actif, ni les personnes derrière des adresses de livraison dont elle ne détient peut-être même pas les courriels.

### La leçon pour le commerce

L'incident ne dit pas que la vitrine a été négligée. Il dit que la couche intermédiaire entre les systèmes doit être revue : moindre privilège pour les comptes d'intégration, rotation des secrets, journalisation de chaque grande requête à la base et surveillance des données qui sortent du réseau, pas seulement du trafic qui entre.

Pour les clients, l'étape immédiate est simple : changer le mot de passe si le compte existe encore, ne pas le réutiliser ailleurs, et traiter tout message en japonais portant leur nom et leur adresse exacts comme suspect jusqu'à preuve du contraire.

Ailleurs sur ce site : les réservations de Frontier sur le serveur de l'attaquant, la faille de Pizza Hut Japon et la faille de CDS Superstores.
