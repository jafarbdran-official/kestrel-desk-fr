---
title: "La faille d'Arara Message au Japon : le bilan final atteint 82 millions d'adresses e-mail chez 369 entreprises, à partir d'une faille d'injection SQL"
date: "2026-12-07"
category: "Fuites de données"
slug: "la-faille-darara-message-au-japon-le"
summary: "La japonaise Paycloud Holdings, dans une divulgation déposée le 4 décembre, a annoncé les résultats d'une enquête externe sur la faille d'Arara Message, un service d'e-mails en masse géré par sa filiale Arara."
cover: "/assets/covers/la-faille-darara-message-au-japon-le.webp"
tags: ["Technologie", "Fuites de données"]
---

### Paycloud établit que 82 millions d'adresses e-mail ont été dérobées dans la faille d'Arara Message

La japonaise Paycloud Holdings, dans une divulgation déposée le 4 décembre, a annoncé les résultats d'une enquête externe sur la faille d'Arara Message, un service d'e-mails en masse géré par sa filiale Arara. Elle a dit que le bilan final des données dérobées s'élève à 82.035.384 adresses e-mail appartenant à 369 entreprises clientes, et que le point de départ était une faille d'injection SQL (des commandes malveillantes saisies dans un champ qu'une base de données lit puis exécute).

### Comment la faille s'est produite

Selon l'entreprise, un tiers a exploité une faille d'injection SQL dans les serveurs du service et a obtenu les identifiants de connexion de chaque serveur, puis les a utilisés pour entrer dans les environnements des entreprises clientes et extraire le contenu des bases de données. Le site japonais Cybersecurity.com, citant la divulgation, a donné une chronologie : des accès soupçonnés d'être de la reconnaissance ont été détectés le 27 octobre ; des messages suspects envoyés via la plateforme de distribution et l'extraction de données ont été confirmés le 28 octobre, jour de l'arrêt de l'environnement partagé. Des données ont été extraites des environnements clients entre le 29 et le 30 octobre, et le service a été entièrement suspendu le 31 octobre selon le site, tandis que la divulgation de l'entreprise dit que la suspension a commencé le 28 octobre.

### Le volume des données

Selon le site, les adresses dérobées comprenaient 47.044.397 adresses avec des données supplémentaires et 34.990.987 adresses sans autres données. Les champs de données varient selon l'entreprise et comprennent les noms, les genres, les dates de naissance, les numéros de téléphone, les numéros de membre et les adresses, et l'entreprise a dit que des dossiers comme les destinataires de distribution étaient également affectés. Le site a expliqué que le chiffre compte des adresses, pas des personnes, et que les numéros de cartes de crédit ne sont pas inclus parce que l'entreprise ne les conserve pas. Le compte est passé des 81.329.467 annoncés dans le rapport du 6 novembre à 82.035.384 aujourd'hui, une hausse d'environ 710.000. Nikkei a dit que l'entreprise avait annoncé qu'au 6 décembre, le chiffre était fixé.

### Après la faille

L'entreprise a dit qu'elle mettra les serveurs affectés au rebut sans les réutiliser, reconstruira tous les serveurs à partir de zéro et séparera les systèmes de gestion des environnements clients. De nouveaux comptes seront émis pour la console d'administration et les API, la vérification d'identité à la connexion sera renforcée, les listes de destinataires ne seront conservées qu'au moment de l'envoi et supprimées ensuite, et la durée de conservation des journaux d'erreurs de distribution sera raccourcie. Elle prévoit de redémarrer le service progressivement dans un nouvel environnement à partir du 8 décembre. Selon le site, jusqu'à environ 7,13 millions de messages suspects se faisant passer pour des sociétés de cartes de crédit ont été envoyés entre le 28 et le 30 octobre, et aucun autre dommage secondaire n'a été annoncé pour autant qu'on ait pu le vérifier.

Mon avis : l'incident rappelle que les services d'e-mails en masse rassemblent les données de dizaines d'entreprises en un seul endroit, de sorte que toute faille dans leurs serveurs devient une fuite étendue. Si vous êtes client d'une entreprise japonaise qui a utilisé ce service, traitez tout message se faisant passer pour une institution financière comme suspect jusqu'à le vérifier sur le site officiel.

Traduction automatique de l'original arabe ; non relue par un rédacteur humain. L'édition arabe est la version de référence.
