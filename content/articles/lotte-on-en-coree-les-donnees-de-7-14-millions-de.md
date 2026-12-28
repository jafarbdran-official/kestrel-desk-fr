---
title: "Lotte On en Corée : les données de 7,14 millions de membres ont fuité, dont des codes d'entrée partagés et des codes de dédouanement"
date: "2026-12-13"
category: "Fuites de données"
slug: "lotte-on-en-coree-les-donnees-de-7-14-millions-de"
summary: "Lotte On, la plateforme de commerce en ligne exploitée par Lotte Shopping en Corée du Sud, a annoncé que les données d'environ 7,14 millions de membres ont été exposées dans un incident survenu à partir du 5 décembre, selon Yonhap, Chosun et le Financial News."
cover: "/assets/covers/lotte-on-en-coree-les-donnees-de-7-14-millions-de.webp"
tags: ["Technologie", "Fuites de données"]
---

Dans un avis publié sur son site le 10 décembre, l'entreprise indique avoir confirmé la fuite de données clients vers 10 h le 5 décembre via un accès externe non autorisé, et que l'attaque a utilisé des « appels système anormaux » venus de l'extérieur pour réaliser des connexions illégales. Elle précise que le nombre de membres touchés identifiés à ce jour est d'environ 7,14 millions, que 3,36 millions d'entre eux n'avaient que leur Connecting Information exposée, utilisée pour identifier une personne, et que 3,78 millions avaient en plus des informations de membre exposées.

C'est là que se voit la différence entre les fuites, car la liste des champs exposés est plus large qu'on ne l'attendrait : nom, numéro de mobile, adresse électronique, identifiant utilisateur, date de naissance, sexe, numéro de client LOTTE Members, code personnel de dédouanement, informations de livraison et adresse de livraison avec numéros de contact, le code d'entrée partagé de l'immeuble, les informations de compte de remboursement et les détails de commande.

Deux champs de cette liste méritent une attention particulière. Le premier est le code d'entrée partagé, le code qui ouvre la porte d'un immeuble ou d'une résidence et que partagent normalement tous les habitants. Sa fuite ne concerne pas seulement son titulaire mais tous ceux qui vivent dans le même bâtiment, car elle livre la connaissance du code censé protéger une entrée physique. Le second est le code personnel de dédouanement, un identifiant utilisé dans les procédures douanières et détourné pour usurper l'identité de quelqu'un lors de l'importation d'envois ou pour agir en son nom.

Lotte On indique avoir appris l'incident vers le 7 décembre, avoir immédiatement bloqué l'adresse IP et le chemin d'accès de l'attaquant, l'avoir signalé à des organismes dont l'Agence coréenne de l'internet et de la sécurité et la Commission de protection des données personnelles, et avoir demandé à la police d'enquêter sur la cause et sur d'éventuels dommages supplémentaires. Elle ajoute informer les clients sur son site et par avis individuels, et mener une enquête complète sur les interfaces de programmation utilisées pour se connecter aux systèmes externes.

Dans un communiqué repris par les journaux coréens, Choo Dae-sik, directeur général de Lotte E-commerce, a déclaré : « Je présente mes excuses sincères pour n'avoir pas pu protéger les précieuses informations personnelles de nos clients », ajoutant que l'entreprise empêcherait d'autres fuites et la propagation des dommages et renforcerait son système de sécurité pour que l'incident ne se reproduise pas.

L'entreprise note que des limites techniques l'empêchent de déterminer quels champs ont fuité pour chaque client, et qu'elle a donc signalé à tous l'ensemble des champs susceptibles d'avoir été exposés. Ce choix est compréhensible au nom de la transparence, mais il met la charge sur le membre : celui qui reçoit une liste de dix champs ne sait pas lesquels le concernent et doit les traiter tous comme exposés.

La question qui s'impose est pourquoi une plateforme de commerce en ligne détient le code d'entrée partagé d'un immeuble d'habitation. La réponse habituelle est que le code est demandé pour faciliter la livraison, afin qu'un livreur puisse ouvrir la porte et remettre la commande. C'est un exemple clair d'un échange fait pour un petit confort, dont le prix se révèle être des données appartenant à des personnes qui n'ont jamais accepté qu'elles soient stockées dans un endroit qu'elles ne contrôlent pas. Les plateformes qui demandent ce champ savent qu'il n'est ni une donnée de paiement ni une donnée d'identité, et le classent donc en « informations de livraison », alors qu'il est en réalité une clé de logement.

Le moment mérite aussi attention : la fuite a eu lieu le matin du 5 décembre et l'entreprise l'a apprise vers le 7 décembre. Deux jours pleins avant que le chemin d'accès ne soit bloqué. Ce n'est pas forcément une négligence, car la détection dépend de ce que voient les systèmes de surveillance, mais cela explique pourquoi le volume de données exposées est plus grand dans les incidents découverts par hasard ou par une plainte externe que par une alerte interne.

En termes de dommage réel, la partie la plus dangereuse de cette fuite n'est pas le courriel ni la date de naissance, mais la combinaison de données d'identité, d'adresse de domicile, de code d'entrée et de compte de remboursement. Cette combinaison suffit à construire un appel convaincant, à demander un remboursement vers un compte que la victime ne possède pas, ou à apparaître à un voisin comme quelqu'un qui connaît le code de la porte.

Pour la réponse, la première chose à faire pour une personne touchée est de changer le code d'entrée partagé si possible, de prévenir la gestion de l'immeuble sinon, de changer le mot de passe Lotte et de tout autre compte utilisant le même, de surveiller toute demande de remboursement ou d'expédition en son nom, et de se méfier des messages demandant de confirmer des données de paiement dans les semaines à venir.

La question qui revient dans les incidents coréens et ailleurs demeure : comment des enregistrements de cette taille sont-ils lus via des « appels anormaux » ? La réponse habituelle est qu'une interface interne a fait confiance à sa source sans la vérifier suffisamment, et que la surveillance observait le nombre de requêtes plutôt que leur forme. L'enquête complète sur les interfaces annoncée par l'entreprise pointe vers cette même possibilité.

Traduction automatique de l'original ; non relue par un rédacteur humain. L'édition en arabe est la version de référence.
