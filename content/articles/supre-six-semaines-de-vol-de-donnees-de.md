---
title: "Supré : six semaines de vol de données de cartes, et les clients n'ont remarqué qu'un message d'erreur"
date: "2026-12-24"
category: "Fuites de données"
slug: "supre-six-semaines-de-vol-de-donnees-de"
summary: "Un attaquant a dérobé les données de cartes des clients de la boutique en ligne de l'enseigne australienne Supré pendant plus de six semaines, du 10 novembre au 24 décembre 2026, selon une révélation d'ABC News. L'opération n'a été découverte que lorsque deux chercheurs indépendants l'ont documentée le 23 décembre, la veille de son arrêt."
cover: "/assets/covers/supre-six-semaines-de-vol-de-donnees-de.webp"
tags: ["Technologie", "Fuites de données"]
---

La méthode n'était pas une intrusion dans le serveur de la boutique mais une fenêtre de paiement factice dessinée par-dessus la vraie. À l'étape de la carte, les champs authentiques étaient masqués et des cases jumelles apparaissaient, recueillant numéro, date d'expiration et cryptogramme avant de les envoyer aux attaquants puis de se fermer, la vraie fenêtre revenant et l'achat se terminant normalement.

La seule chose que les victimes ont remarquée, selon Jamieson O'Reilly, de la société de sécurité Dvuln qui a vérifié l'attaque pour ABC, c'est qu'on leur demandait de saisir leurs données une seconde fois. « Parfois on tape un caractère de travers et le site fait tout recommencer, et c'est tout ce que les gens remarquent. Ils penseront que le site a un bug », a-t-il dit, alors que l'attaquant détenait déjà la carte et une partie des données personnelles.

Ce qui a été pris n'est pas seulement la carte : numéros complets, dates d'expiration et cryptogrammes, avec noms, adresses e-mail, téléphones et adresses postales. L'analyse du code malveillant a montré qu'il visait environ 30 % du trafic du site, ce qui explique que tous les visiteurs ne voyaient pas la fausse fenêtre.

L'entrée n'était pas le site de Supré mais un outil de mesure d'audience tiers nommé SkyGlue. C'est la partie qui se répète dans presque tous les cas de ce type : le code du commerçant peut être sain, mais le script d'analyse d'un prestataire s'exécute dans la même page de paiement et atteint ce que tape le client.

Supré a indiqué avoir désactivé l'outil et déjoué l'attaque, et que ses spécialistes internes et indépendants avaient vérifié que le site fonctionne désormais en sécurité. Elle a dit avoir prévenu les clients concernés sans préciser combien ; les données publiques de trafic évoquent plus d'un million de visiteurs par mois, et 7NEWS fait état de plus de 30 000 clients touchés.

La campagne a d'abord été documentée par le chercheur britannique Scott Helme, puis séparément par Sansec, société néerlandaise qui traque le skimming numérique. Sansec indique que Supré est l'une des dizaines d'enseignes visées de la même manière depuis octobre par un groupe que les chercheurs appellent QuickFetch.

Rien n'indique que les paiements par portefeuille numérique comme Apple Pay, Google Pay ou PayPal aient perdu leurs données de la même façon, ces portefeuilles ne transmettant pas le numéro complet à la page. C'est une distinction pratique : ici, la protection ne venait pas de la vigilance de l'acheteur mais du fonctionnement du portefeuille.

La perte financière directe retombe le plus souvent sur les banques émettrices, qui remboursent les opérations non autorisées, selon des experts cités par ABC. Ce qui n'est pas remboursé de la même manière, c'est le paquet de données personnelles, nom, adresse, téléphone et e-mail, qui alimente ensuite des messages d'hameçonnage convaincants et survit à l'annulation de la carte.

L'incident s'inscrit dans une vague d'attaques financières sans précédent en Australie ce mois-ci, même si le skimming de masse des pages de paiement y restait rare. Le conseil pratique pour qui a acheté là pendant la période : surveiller le relevé, demander une nouvelle carte si l'enseigne a prévenu directement, et se méfier de tout message redemandant les données de la carte.

Ce que le communiqué ne change pas, c'est le bilan : six semaines et demie de travail dans une seule page de paiement, un outil de prestataire que personne n'a lu, et une fausse fenêtre qui ressemblait à un bug ordinaire. La question sans réponse reste combien de cartes sont sorties, et qui paie pour les données qu'une annulation de carte ne récupère pas.
