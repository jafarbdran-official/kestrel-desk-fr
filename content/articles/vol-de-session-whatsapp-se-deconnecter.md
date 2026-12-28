---
title: "Vol de session WhatsApp : se déconnecter ne suffit plus, et le document que vous ouvrez est celui qui accorde les droits d'administrateur"
date: "2026-12-25"
category: "Sécurité des entreprises"
slug: "vol-de-session-whatsapp-se-deconnecter"
summary: "L'unité de recherche d'Acronis a publié les détails d'une vaste opération de vol de comptes WhatsApp visant les petites et moyennes entreprises d'Asie-Pacifique, notamment d'Asie du Sud-Est, selon The Hacker News le 23 décembre."
cover: "/assets/covers/vol-de-session-whatsapp-se-deconnecter.webp"
tags: ["Technologie", "Sécurité des entreprises"]
---

L'unité de recherche d'Acronis a publié les détails d'une vaste opération de vol de comptes WhatsApp visant les petites et moyennes entreprises d'Asie-Pacifique, notamment d'Asie du Sud-Est, selon The Hacker News le 23 décembre. Le chercheur de l'unité Oleg Ishanov a indiqué qu'un acteur unique ou un petit groupe s'empare de comptes WhatsApp d'entreprise par un seul agent corrompu, envoie de fausses factures aux clients puis vole des informations de messagerie, de cloud et de comptes bancaires.

La méthode commence par un faux document professionnel qui arrive sur WhatsApp et qui, ouvert via WhatsApp Web ou l'application de bureau, installe un programme d'accès à distance légitime, l'agent ManageEngine Endpoint Central. Cet agent se connecte à un serveur distant contrôlé par l'attaquant, d'où la session WhatsApp Web de la victime est copiée avec des outils jamais documentés auparavant nommés WA Extractor et WA Sync, ce qui place le compte de la victime entre les mains de l'attaquant sans mot de passe, sans code à usage unique et sans scan de QR code. L'infrastructure de serveurs la plus ancienne de ce type date de mai 2026, de nouveaux serveurs ont été ajoutés entre juin et octobre, et environ cinquante adresses de serveurs malveillants ont été recensées.

La condition technique qui rend cela possible mérite explication car ce n'est pas une faille de WhatsApp : la confiance dans WhatsApp Web n'est pas un mot de passe demandé à chaque fois mais une session stockée dans le navigateur. Qui lit les fichiers du navigateur sur une machine lit la session, et peut la charger dans son propre navigateur pour que le système le voie comme le titulaire du compte. C'est pourquoi les chercheurs disent qu'une session volée peut être utilisée quelques minutes après avoir été prise, et pourquoi WA Sync ne s'arrête pas à la session WhatsApp mais collecte tous les cookies du navigateur et les mots de passe enregistrés, exposant messagerie, banque et cloud par la même voie.

L'entrée n'est pas un exploit complexe mais un oui humain : le faux document demande à la victime des droits d'administrateur via la fenêtre de contrôle de compte d'utilisateur de Windows, en répétant la demande jusqu'à cent fois, et certaines variantes utilisent une technique connue pour contourner cette fenêtre. Qui clique oui donne à un programme légitime des droits suffisants pour tout ce qui suit, et c'est le plus troublant de l'affaire : les outils ne sont pas tous malveillants en eux-mêmes, un agent de gestion de parc connu, des outils système et un document professionnel.

Qui est réellement exposé ici ? L'employé qui utilise WhatsApp Web ou l'application de bureau sur une machine Windows et ouvre des documents professionnels venant de clients ou de fournisseurs, dans une petite entreprise sans équipe technique capable de distinguer un agent de gestion légitime d'un faux. Ceux qui se croient exposés sans l'être sont ceux qui utilisent WhatsApp uniquement sur le téléphone et n'ouvrent jamais la version web : cette voie exige un ordinateur et un programme qui s'installe, pas un message sur un téléphone.

La conséquence facile à négliger est que le compte volé sert à élargir l'attaque : les fausses factures partent vers des parties qui font confiance au compte, le message arrive donc d'un expéditeur que la nouvelle victime connaît, et l'infection voyage par la confiance même sur laquelle l'activité s'est construite.

La décision qu'un responsable de petite ou moyenne entreprise doit prendre tient en quatre points. Premièrement, aucun droit d'administrateur pour un document : voir la fenêtre de contrôle de compte à l'ouverture d'un fichier professionnel suffit à s'arrêter, et un employé ne doit pas cliquer oui sur une demande qu'il ne comprend pas. Deuxièmement, traiter la session WhatsApp Web comme un identifiant : fermer périodiquement les sessions inutilisées, vérifier les appareils liés dans les réglages de l'application et garder WhatsApp Web dans un profil de navigateur séparé sans mots de passe enregistrés. Troisièmement, surveiller les installations non autorisées d'outils d'accès à distance, car l'attaquant utilise ici un outil légitime et n'a besoin d'aucun logiciel malveillant pour commencer. Quatrièmement, un plan de réponse écrit qui sait que se déconnecter de WhatsApp ne suffit pas, car l'agent reste sur la machine et revient chercher une nouvelle session, et la première étape est d'isoler l'appareil et de retirer l'agent avant de réémettre toutes les sessions et tous les mots de passe.

Il y a une leçon sur la confiance dans le canal de travail lui-même : les entreprises de la région utilisent WhatsApp comme canal d'affaires principal, ce modèle d'attaque n'a donc pas besoin de traduction, car une fausse facture sur WhatsApp n'étonne personne. La différence est que celui qui ouvre le document doit savoir que sa source n'est pas forcément celui qui apparaît dans la conversation.

Ce que nous ne savons pas : combien d'entreprises ont été touchées, combien a été volé, si les comptes ont servi à des virements réels et si l'entreprise elle-même a publié un avertissement formel aux utilisateurs. Ce que nous savons : l'infrastructure est toujours en place, les chercheurs ont compté une cinquantaine de serveurs, et ce type d'opération se mesure au nombre de personnes ayant cliqué oui, non au nombre ayant franchi un pare-feu.

### Articles liés

Le prix est devenu normal : comment la règle « trop bon marché, donc arnaque » a cessé de valoir

Deux fuites en Asie : SOOP signale 668 membres exposés par injection SQL et Atlas Kitchen alerte ses clients à Singapour

Émirats : le délai des SMS s'achève le 31 décembre, et l'usurpateur du nom d'expéditeur passait par un intermédiaire, pas par le réseau
