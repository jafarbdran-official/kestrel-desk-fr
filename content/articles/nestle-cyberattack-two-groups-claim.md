---
title: "Nestlé enquête sur un possible incident de cybersécurité après que deux groupes d'extorsion ont revendiqué le vol de données"
date: "2026-12-10"
category: "Ransomware"
slug: "nestle-cyberattack-two-groups-claim"
summary: "Le groupe suisse agroalimentaire Nestlé dit enquêter sur des « indices d'un incident de cybersécurité » après que deux groupes d'extorsion en ligne ont affirmé avoir pénétré dans ses systèmes et volé des données. BleepingComputer et SecurityWeek rapportaient le 8 décembre que l'entreprise n'a pas confirmé le vol de données et n'a pas expliqué comment l'incident s'est produit."
cover: "/assets/covers/nestle-cyberattack-two-groups-claim.webp"
tags: ["Technologie", "Ransomware"]
---

Le groupe suisse agroalimentaire Nestlé dit enquêter sur des « indices d'un incident de cybersécurité » après que deux groupes d'extorsion en ligne ont affirmé avoir pénétré dans ses systèmes et volé des données. BleepingComputer et SecurityWeek rapportaient le 8 décembre que l'entreprise n'a pas confirmé le vol de données et n'a pas expliqué comment l'incident s'est produit. Tout ce qui suit et qui vient des deux groupes est une affirmation que l'entreprise n'a pas confirmée.

### Ce qu'a dit l'entreprise

Un porte-parole de Nestlé a déclaré à BleepingComputer : « Nestlé enquête actuellement sur des indices d'un incident de cybersécurité. Nous avons fait appel à des experts externes en cybersécurité pour travailler avec nos équipes afin d'évaluer sa nature et son ampleur. » Il a ajouté : « À ce stade, nous n'avons identifié aucun impact sur nos opérations, qui se poursuivent normalement. » SecurityWeek cite l'entreprise disant qu'elle prendra les mesures appropriées au fil de l'enquête.

### Le premier groupe : Emperador

Dans la soirée du dimanche 6 décembre, un groupe qui se fait appeler Emperador a inscrit l'entreprise sur son site d'extorsion, publié 218,4 Ko de données qu'il dit volées et exigé une rançon de 80 millions de dollars. Le groupe affirme avoir volé 51 Go dans environ 360 000 fichiers, dont des enregistrements Microsoft Entra ID (anciennement Azure Active Directory), des photos de badges de salariés, des journaux de paiement, des informations financières, des données personnelles de clients et des données de postes SAP. SecurityWeek ajoute que le groupe veut un paiement en bitcoins ou en monero, donne à l'entreprise jusqu'au 26 décembre avant de diffuser les données, et parle de plus de 138 000 photos de badges et de données sur les prestations sociales et le système de paiement NestPay.

### Le second groupe : The Cabal

Lundi, un autre groupe connu sous le nom de The Cabal a également affirmé avoir pénétré chez Nestlé et a publié une archive compressée de 62 Mo qui, selon lui, contient 987 400 enregistrements du répertoire Entra ID de l'entreprise. Selon BleepingComputer, Emperador a donné un chiffre presque identique : 987 909 enregistrements.

Le site indique avoir examiné des échantillons de données des deux groupes et confirmé qu'ils contiennent des enregistrements d'utilisateurs Entra ID concordants, avec des identifiants de compte, noms, adresses e-mail, intitulés de poste et services identiques, couvrant à la fois des comptes internes de salariés et des comptes invités externes. L'ensemble de The Cabal contient des informations supplémentaires comme les sites de bureaux, les numéros de téléphone, les noms d'entreprise et le statut des comptes. Emperador a aussi publié des journaux internes datés du 8 octobre 2026 qui semblent provenir de l'infrastructure de traitement des paiements NestPay, mais BleepingComputer précise que les journaux qu'il a examinés ne contiennent aucune donnée personnelle de clients ni numéro de carte. Les deux groupes ont menacé de publier davantage de données.

SecurityWeek ajoute qu'un site français, Cyberattaque, a obtenu un échantillon d'Emperador et confirmé la présence de comptes Microsoft de salariés et d'invités de Nestlé, de données personnelles, d'identifiants et de mentions d'Amazon Web Services, de services internes et du prestataire de paiement Adyen.

### Les deux groupes sont-ils liés ?

BleepingComputer estime que les enregistrements concordants et les chiffres presque identiques suggèrent une même source, mais qu'il n'est pas clair si les groupes sont liés, s'ils ont obtenu les données auprès d'un tiers commun ou s'ils ont attaqué Nestlé séparément. SecurityWeek évoque un courtier d'accès initial partagé, des affiliés qui se recoupent, ou l'un republiant les données de l'autre. Ce sont des hypothèses de ces médias, pas des faits confirmés.

Selon BleepingComputer, The Cabal est un groupe d'extorsion par vol de données relativement récent qui a revendiqué la semaine dernière une intrusion chez DoorDash assistée par IA et publié un échantillon de 6,9 millions d'enregistrements de consommateurs. Have I Been Pwned a ensuite analysé un ensemble plus large prétendument volé lors de cette intrusion et trouvé environ 274 millions d'adresses e-mail uniques.

### Ce à quoi il faut faire attention

Voici mes recommandations générales. Des enregistrements d'annuaire avec noms, e-mails, intitulés de poste et services servent au hameçonnage ciblé contre le personnel et les fournisseurs de l'entreprise, donc les faux messages se faisant passer pour les ressources humaines ou le support informatique risquent d'augmenter. Les invités et partenaires qui détiennent des comptes invités chez Nestlé devraient se méfier de tout message demandant un mot de passe ou un code de connexion, et n'ouvrir les systèmes que par des liens officiels.

### Mon avis

Ceci est mon opinion personnelle. Ce qui frappe n'est pas le chiffre mais la concordance entre deux groupes différents sur les mêmes enregistrements d'annuaire, ce qui suggère que les données passent par plus d'une partie avant publication. L'exigence de 80 millions de dollars est un chiffre d'ouverture et ne dit rien du dommage réel. Nestlé n'a pas confirmé qu'il y ait eu vol, et ce que les groupes ont publié peut n'être qu'un annuaire d'utilisateurs, pas des systèmes de production ou de paiement. J'attends que l'entreprise indique d'où viennent les données avant de juger l'ampleur de l'incident.

Traduction automatique de l'original arabe ; non révisée par un rédacteur humain. L'édition arabe fait référence.
