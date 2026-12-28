---
title: "Microsoft corrige plus de 1 300 failles lors du dernier Patch Tuesday de 2026, dont deux exploitées et Exchange sans correctif définitif"
date: "2026-12-10"
category: "Vulnérabilités"
slug: "microsoft-last-patch-tuesday-2026"
summary: "Microsoft a publié le mardi 8 décembre des mises à jour corrigeant plus de 1 300 vulnérabilités dans Windows et les logiciels associés, lors de la dernière édition du « Patch Tuesday » de 2026. Les chiffres varient légèrement selon les sources : Krebs on Security évoque au moins 1 326 failles, dont 105 classées « critiques », tandis que CyberScoop et CSO Online parlent de 1 329."
cover: "/assets/covers/microsoft-last-patch-tuesday-2026.webp"
tags: ["Technologie", "Vulnérabilités"]
---

Microsoft a publié le mardi 8 décembre des mises à jour corrigeant plus de 1 300 vulnérabilités dans Windows et les logiciels associés, lors de la dernière édition du « Patch Tuesday » de 2026. Les chiffres varient légèrement selon les sources : Krebs on Security évoque au moins 1 326 failles, dont 105 classées « critiques », tandis que CyberScoop et CSO Online parlent de 1 329. Krebs la décrit comme la deuxième plus grande vague de mises à jour de l'histoire de l'entreprise.

### Deux failles réellement exploitées

Selon CyberScoop, l'entreprise indique que deux failles montrent des signes d'exploitation réelle : dans Azure API Management (CVE-2026-139934, élévation de privilèges) et dans Exchange Server (CVE-2026-145693, usurpation). Les notes de version ne disent ni qui les a exploitées, ni contre qui, ni comment, seulement que l'exploitation a été observée.

Krebs décrit celle d'Azure avec une note de 9,8 sur l'échelle CVSS et indique que les attaquants l'ont utilisée pour voler des identifiants d'interfaces de programmation, ce qui oblige les organisations touchées à renouveler ces identifiants même après la mise à jour. CyberScoop indique que le correctif est disponible.

Celle d'Exchange est une faille de type cross-site scripting (XSS) dans Outlook Web Access. Krebs cite Adam Barnett, de Rapid7 : l'attaquant envoie au serveur un courriel contenant du texte malveillant et, si l'utilisateur l'ouvre dans Outlook sur le web, il peut lire ou envoyer du courrier au nom de la victime. CSO Online dit qu'elle est la plus dangereuse de la vague, avec 9,3, et que l'entreprise l'a découverte dimanche. Selon Krebs, aucun correctif définitif n'est encore disponible ; l'entreprise a réactivé une atténuation temporaire déjà utilisée en juillet pour une faille précédente, sans fixer de date pour le correctif permanent.

Krebs cite Chris Goettl, d'Ivanti, sur les effets secondaires connus de cette atténuation : l'impression de calendriers depuis Outlook Web Access ne fonctionne pas, les images intégrées peuvent ne pas s'afficher, les calendriers publiés peuvent renvoyer une erreur HTTP 500 et le contrôle d'état « OWACalendar.Proxy » peut apparaître comme défaillant. Il a indiqué que les administrateurs avaient été invités à retirer l'atténuation après la mise à jour de juillet, que l'atténuation retirée ne revient pas d'elle-même et qu'il faut d'abord vérifier son état sur chaque serveur. Il a ajouté qu'Exchange Server 2016 et 2019 ne recevront jamais de correctif et que la recommandation de l'entreprise est de les considérer comme exposés en permanence. C'est ce qu'a dit Goettl, tel que Krebs le rapporte.

### Deux failles divulguées avant le correctif

La vague corrige aussi deux failles connues publiquement avant la mise à jour et sans exploitation connue, selon CSO Online. La première concerne Entra Connect (CVE-2026-20961) et permet à quiconque peut modifier des comptes Active Directory locaux de détourner un compte cloud privilégié et de prendre le contrôle du tenant cloud. Jack Bicer, d'Action1, explique que la faille tient à la « correspondance forte » entre le compte local et le compte cloud. La seconde concerne le lecteur d'écran Narrateur (CVE-2026-135312) et permet à quiconque a un accès physique de contourner l'écran de verrouillage. Les deux sont classées « importantes » et non « critiques ».

### Une faille IIS et une seule requête HTTP

La vague comprend le correctif de CVE-2026-142748, une faille d'exécution de code à distance dans .NET Framework notée 9,8. Elle a été découverte par Adam Cuez, de l'équipe Searchlight Cyber, selon CyberScoop ; elle touche IIS avec ASP.NET Framework et permet à un attaquant non authentifié d'exécuter du code avec une seule requête HTTP. Searchlight dit qu'il s'agit d'une faille logique et non d'un défaut de mémoire, qu'elle a été confirmée sur une installation neuve en configuration par défaut et qu'elle touche Windows Server de 2012 à 2025. L'entreprise et OpenAI, dont les modèles ont aidé les recherches, ont indiqué retenir les détails techniques pour l'instant et avoir partagé des options d'atténuation avec Cloudflare et Akamai.

### Pourquoi ce chiffre énorme ?

CSO Online indique que Microsoft a corrigé cette année près de 6 500 failles, soit 474 % de plus que les 1 130 de l'an dernier et au-delà du record précédent (1 261 en 2020). CyberScoop donne un total de 6 861, en hausse de plus de 439 %. La différence entre les deux chiffres tient à la méthode de comptage de chaque média, et je n'ai rien trouvé dans les deux sources qui l'explique.

Les deux sites citent Satnam Narang, de Tenable : l'intelligence artificielle a changé la recherche de failles en permettant aux chercheurs d'en trouver plus vite grâce aux modèles de pointe et ouverts, et ce qui était un record annuel est devenu un chiffre mensuel. Si le rythme se maintient (environ 1 269 failles par mois), 2027 pourrait voir entre 12 000 et 15 000 vulnérabilités, mais il a précisé que le nombre qui touche réellement la plupart des organisations est bien plus faible. Andrew Grotto, chercheur à l'université Stanford, a dit que ce record alerte sur le risque de dépendre de quelques entreprises.

### Mon avis

Ceci est mon opinion personnelle. Je pense que le grand chiffre trompe s'il est lu seul, et c'est ce que dit Narang lui-même. Qui administre un réseau n'a pas besoin de lire 1 329 entrées, mais trois ou quatre : celle d'Exchange sans correctif définitif, le renouvellement des identifiants Azure et celle d'IIS dont l'équipe de recherche retient les détails pour l'instant. Et je trouve notable que la bonne et la mauvaise nouvelle viennent des mêmes outils : les modèles d'IA qui trouvent les failles plus vite servent aux défenseurs comme aux attaquants. Et comme Exchange 2016 et 2019 ne seront pas corrigés, je pense que ceux qui les exploitent doivent prévoir de passer à une version prise en charge.

Traduction automatique de l'original arabe ; non révisée par un rédacteur humain. L'édition arabe fait référence.
