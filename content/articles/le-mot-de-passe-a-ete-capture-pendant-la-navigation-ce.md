---
title: "Le mot de passe a été capturé pendant la navigation : ce que dit vraiment l’avis de Cdiscount"
date: "2026-12-18"
category: "Fuites de données"
slug: "le-mot-de-passe-a-ete-capture-pendant-la-navigation-ce"
summary: "Le 15 décembre, l'entreprise française de commerce en ligne Cdiscount a envoyé à ses clients une lettre indiquant que son site avait été frappé par une cyberattaque ayant entraîné le vol de données personnelles."
cover: "/assets/covers/le-mot-de-passe-a-ete-capture-pendant-la-navigation-ce.webp"
tags: ["Technologie", "Fuites de données"]
---

Le 15 décembre, l'entreprise française de commerce en ligne Cdiscount a envoyé à ses clients une lettre indiquant que son site avait été frappé par une cyberattaque ayant entraîné le vol de données personnelles. La lettre, vue par franceinfo de Radio France, dit que les services de cybersécurité de Cdiscount ont détecté que le site « a fait l'objet d'un acte malveillant externe », et que « les données que vous avez saisies lors de votre navigation sur notre site ont pu être capturées par un tiers ».

Les données concernées, selon la lettre : noms, prénoms, dates de naissance, adresses postales, adresses mail et mots de passe. L'entreprise dit que « vos données bancaires ne sont pas concernées par cet incident » mais n'indique pas combien de clients sont touchés. Elle ajoute que « toutes les actions de sécurisation nécessaires ont été déployées immédiatement : l'incident est résolu et le site est sécurisé. Nous avons déjà réinitialisé votre mot de passe ». Elle dit que les données « pourraient être utilisées pour des tentatives de fraude et de phishing », et que l'incident « sera notifié » à la CNIL.

La phrase la plus importante de la lettre n'est pas la liste des données mais la description de l'événement : des données saisies pendant la navigation sur le site ont pu être capturées par un tiers. Cela décrit une capture au moment de la saisie, non une extraction depuis une base de données. La différence compte pour l'analyse, même si elle semble identique au client.

Dans une fuite de base de données, un attaquant atteint une table de noms et de mots de passe stockés, et les questions portent sur le stockage et le hachage. Dans une capture à la saisie, du code malveillant exécuté dans les pages du site enregistre ce que l'utilisateur tape avant l'envoi au serveur. C'est ce qu'on appelle le web skimming ou skimming de paiement, c'est courant sur les sites de commerce en ligne, et cela arrive souvent par un script externe, un plugin compromis ou une faille dans la page de paiement.

Si cette lecture est juste, les questions que l'entreprise doit se poser sont plus larges que « qui est entré ? ». Combien de jours le code a-t-il tourné ? Quelles pages exactement : la connexion seulement, la création de compte ou le paiement ? Et les données ont-elles été capturées à la frappe ou à l'envoi, car cela décide si des données de carte sont passées par la page. Cdiscount dit que les données bancaires ne sont pas concernées, ce qui est parfaitement possible si le paiement se fait sur la page d'un prestataire externe, mais cela demande une confirmation et non une déduction.

### Pourquoi un mot de passe compte plus qu'un nom et une adresse

Votre nom, votre adresse et votre date de naissance ont de la valeur pour le phishing, mais un mot de passe a de la valeur partout ailleurs. Les gens réutilisent leurs mots de passe, et beaucoup en utilisent un seul pour le mail, pour une boutique et pour la banque. Quand le mot de passe d'une boutique sort avec une adresse mail, le premier geste de l'attaquant n'est pas une fraude contre la boutique mais l'essai du même mot de passe contre le mail et les services financiers, un processus automatisé et rapide.

Réinitialiser le mot de passe est donc juste mais insuffisant. La réponse complète inclut l'invalidation des sessions ouvertes, car quelqu'un entré dans le compte avant la réinitialisation peut encore y être, et l'indication à l'utilisateur de ce qu'il faut faire pour les autres comptes où le même mot de passe sert. La lettre ne dit pas si les sessions ont été invalidées.

### Le mail de réinitialisation est lui-même une occasion de phishing

Il y a un détail pratique que presque toute la couverture omet : quand une entreprise annonce une fuite et demande aux clients de changer de mot de passe, des criminels envoient des mails imitant le message de l'entreprise et demandant de « confirmer le compte » ou de « changer le mot de passe depuis ce lien ». Comme l'utilisateur attend un message de l'entreprise, il clique.

La règle ici tient en une ligne : ne changez jamais un mot de passe depuis un lien d'un message, seulement depuis le site tapé dans le navigateur ou depuis l'app officielle. Et une seconde : si un message demande des données de carte ou un code sous prétexte de « sécuriser votre compte après la fuite », il ne vient pas de l'entreprise, car aucune entreprise légitime ne demande des données de carte par mail.

Elle ne donne aucun nombre de clients, aucune durée pour le code, aucun récit de la découverte et aucune indication sur la notification du régulateur dans le délai légal. La notification à la CNIL est au futur (« sera notifié »), ce qui signifie que la lettre aux clients est arrivée avant la notification formelle. C'est permis par le droit européen quand le retard est justifié, mais cela vaut d'être suivi.

Le nombre manquant n'est pas une formalité. Il détermine l'échelle du risque, si l'incident mérite une déclaration sur le site de l'entreprise et pas seulement un mail, et si les régulateurs ouvrent une enquête. Une entreprise qui ne donne pas de nombre laisse le client juger sans information.

Cinq étapes dans l'ordre. D'abord, changez le mot de passe Cdiscount depuis le site lui-même, pas depuis un lien. Ensuite, changez le même mot de passe partout ailleurs, surtout sur le mail. Puis activez la vérification en deux étapes sur le mail et sur le compte bancaire. Ensuite, attendez-vous à du phishing portant votre nom et peut-être un numéro de commande, et ne cliquez rien. Enfin, vérifiez les relevés de carte dans les semaines à venir et signalez toute opération que vous ne reconnaissez pas.

L'incident rappelle que la page de paiement n'est pas une page ordinaire. Tout script externe chargé là est une porte, tout vieux plugin de la boutique est une porte, et tout accès au système de gestion de contenu peut poser du code sur la page. Les commerçants qui veulent protéger leurs clients ont besoin de trois pratiques : inventorier les scripts qui tournent sur la page de paiement et les revoir régulièrement, surveiller les pages pour des changements inattendus, et fixer une politique de sécurité de contenu qui bloque les scripts de sources inconnues. Rien de cela n'empêche un incident, mais cela le raccourcit de semaines à heures, et la différence entre une semaine et une heure est celle entre quelques centaines et quelques centaines de milliers de mots de passe.

Ailleurs sur ce site : la Protection Avancée de Google, le Redmi Note 18 et le Galaxy S26 Defence.

Aussi en arabe : النسخة العربية · et en anglais : English version.
