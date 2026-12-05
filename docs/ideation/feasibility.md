# Étude de faisabilité

*Jeu de cartes historiques connecté, ἱστορία TCG. Version de travail du 5 décembre 2026.*

> Conformément au sujet, nous ne choisissons ici aucune technologie. Nous décrivons ce que le problème impose à toute solution et nous comparons les options qu'il laisse ouvertes. Le choix reviendra à la phase 2. Tous les chiffres reposent sur des hypothèses énoncées explicitement, à affiner avec des devis et nos entretiens.

## 1. Faisabilité technique

### Ce que le problème impose

Pour tenir notre promesse, toute solution devra identifier chaque carte de façon unique et impossible à copier, être lisible par un smartphone grand public sans matériel supplémentaire, tenir un registre fiable de qui possède quelle carte, permettre de transférer cette propriété au moment d'un échange, et reconnaître visuellement la carte pour y ancrer le personnage en réalité augmentée. Le tout doit fonctionner dans les conditions réelles de jeu : en boutique, en salon, parfois avec une connexion réseau médiocre.

### Les options ouvertes

**Identifier la carte.** Trois familles d'options se présentent, avec un vrai compromis entre sécurité et coût.

| Option | Sécurité | Coût unitaire (ordre de grandeur) |
|---|---|---|
| QR code unique imprimé | Copiable par simple photo ou photocopie | Quasi nul |
| Puce NFC basique | Son identifiant peut être recopié sur une puce clone | Quelques centimes (hypothèse) |
| Puce NFC authentifiante (type NTAG 424 DNA de NXP) | Chiffrement AES 128 bits et code qui change à chaque lecture, conçu contre le clonage | 0,49 € l'unité observé en petite série (8 000 pièces), moins en grand volume |

Seule la troisième famille tient vraiment la promesse anti-contrefaçon. C'est aussi la plus chère, ce qui pèse directement sur l'économie du projet (partie 3).

**Tenir le registre de propriété.** Une base de données centralisée est simple, rapide et permet de corriger une erreur ou de geler une carte volée, mais elle demande aux joueurs de faire confiance à l'éditeur. Un registre distribué de type blockchain apporte de la transparence, mais son irréversibilité complique la gestion des vols et des litiges, son image est mauvaise auprès de nombreux joueurs depuis la vague des NFT, et il nous rapprocherait d'un cadre réglementaire contraignant (partie 2).

**Afficher la réalité augmentée.** Les kits natifs d'Apple et de Google (ARKit, ARCore) savent reconnaître une image et y ancrer un modèle 3D. Un moteur multiplateforme permettrait de ne développer qu'une fois pour iPhone et Android. La réalité augmentée dans le navigateur éviterait l'installation d'une appli, mais son support reste limité sur iPhone.

**Attribuer un état et des statistiques à chaque exemplaire.** Chaque carte reçoit à sa fabrication l'un des cinq états (« Neuf », « Quasi neuf », « Patiné », « Usé », « Dégradé ») et des statistiques tirées au hasard dans une fourchette qui dépend de cet état. L'état est imprimé sur la carte, ce qui impose cinq variantes d'impression par personnage et une étape d'appairage : chaque puce doit être programmée avec l'état de la carte dans laquelle elle est insérée. Les statistiques, elles, ne sont pas imprimées et ne se lisent qu'au scan. Elles peuvent être conservées dans le registre central, ce qui demande une connexion pour les lire, ou inscrites dans la puce sous forme chiffrée, ce qui permet de jouer hors ligne mais limite la place disponible. Le tirage doit être impossible à prédire ou à manipuler. Un risque reste à traiter : une puce se lit à travers l'emballage, et n'importe qui pourrait scanner des boosters encore fermés pour ne garder que les meilleurs exemplaires. Pour l'éviter, l'application ne révélera rien d'une carte tant qu'elle n'aura pas été enregistrée par son premier propriétaire, et un emballage qui bloque la lecture des puces est une piste à étudier.

**Jouer en ligne.** Des duels en temps réel entre deux joueurs supposent un serveur qui arbitre la partie et vérifie que chacun possède bien les cartes qu'il joue.

### Dépendances externes

Le projet dépend de plusieurs acteurs que nous ne maîtrisons pas : un fournisseur de puces (NXP pour les puces citées), un fabricant de cartes capable d'intégrer une antenne dans une carte de jeu (peu nombreux, Cartamundi a travaillé sur le sujet avec le projet européen PING), les boutiques d'applications d'Apple et de Google, un prestataire de paiement pour le site d'échange, un hébergeur, et des illustrateurs et artistes 3D.

### Limites matérielles et points de blocage

Une carte de jeu standard (63 × 88 mm) est très fine. L'antenne doit s'y intégrer sans surépaisseur visible ni rigidité qui gênerait le mélange, et une carte pliée peut casser son antenne. Une partie des smartphones Android d'entrée de gamme n'a pas de NFC, ce qui exclut certains joueurs du scan. Le scan NFC et la caméra se feront en deux temps : on pose la carte pour l'identifier, puis on la vise pour la voir s'animer. Les cartes holographiques ou brillantes, très prisées des collectionneurs, peuvent gêner la reconnaissance d'image à cause des reflets.

Côté sécurité, deux risques ressortent. Si les clés de chiffrement des puces fuitent, des contrefaçons pucées deviennent possibles, la gestion des clés est donc critique. Et la puce prouve que la puce est authentique, pas que la carte est en bon état : un fraudeur pourrait transplanter la puce d'une carte abîmée dans une fausse carte en parfait état. Les photos de la carte enregistrées à chaque transfert sont une piste pour limiter ce risque. L'état imprimé aide aussi : l'application affiche l'état attendu de la carte scannée, et une puce « Dégradé » glissée dans une fausse carte imprimée « Neuf » se repère immédiatement.

Enfin, chaque personnage animé en 3D représente un vrai travail de modélisation et d'animation, d'autant que son état doit aussi se voir sur le modèle, ce qui limite le nombre de personnages animés que nous pourrons proposer au lancement.

## 2. Faisabilité légale et réglementaire

*Nous ne sommes pas juristes : chaque point ci-dessous sera validé avec un professionnel avant tout lancement.*

### Données personnelles

| Donnée traitée | Pourquoi | Base légale envisagée |
|---|---|---|
| Compte (pseudo, e-mail, date de naissance) | Créer le compte, vérifier l'âge | Exécution du contrat (CGU) |
| Lien entre une carte et son propriétaire, historique des transferts | Prouver la propriété, sécuriser les échanges | Exécution du contrat |
| Signalements de vol | Bloquer le transfert d'une carte volée | Intérêt légitime, à confirmer |
| Identité et revenus des vendeurs sur le site | Paiement, déclarations fiscales | Obligation légale |
| Résultats de duels, classements | Faire fonctionner le jeu | Exécution du contrat |
| Communications marketing | Informer des nouvelles éditions | Consentement |

Nous ne prévoyons aucune donnée sensible. L'image de la caméra utilisée pour la réalité augmentée sera traitée sur le téléphone, sans être envoyée ni stockée. L'historique des propriétaires sera affiché sous forme de pseudonymes ou de simple nombre de propriétaires, jamais de noms réels.

Deux points demandent une attention particulière. D'abord les mineurs : de nombreux joueurs de TCG ont moins de 15 ans, et en France, quand un traitement repose sur le consentement, un mineur de moins de 15 ans ne peut pas le donner seul, il faut aussi l'accord d'un parent. C'est une des raisons pour lesquelles nous ciblons d'abord les majeurs. Ensuite les vols : désigner une personne comme suspecte toucherait à des données relatives aux infractions, très encadrées par le RGPD. Le signalement sera donc attaché à la carte et non à la personne qui la scanne : l'appli bloque le transfert et invite à porter plainte, sans accuser personne.

### Plateforme d'échange

Le site d'échange fait de nous une plateforme en ligne au sens du Digital Services Act européen, avec des obligations de signalement des contenus illicites et de traçabilité des vendeurs professionnels. La directive DAC7 nous obligerait aussi à déclarer à l'administration fiscale les revenus des vendeurs qui dépassent 30 ventes ou 2 000 € par an. Pour ne pas détenir nous-mêmes l'argent des utilisateurs, ce qui exigerait un agrément d'établissement de paiement, nous passerions par un prestataire de paiement agréé.

### Réglementation du produit

Si le jeu est conçu ou destiné à des enfants de moins de 14 ans, il relève de la réglementation sur la sécurité des jouets, avec marquage CE et tests de conformité. Le nouveau règlement européen 2025/2509, en vigueur depuis janvier 2026 et applicable à partir d'août 2030, imposera un passeport numérique du produit, ce que notre puce pourrait d'ailleurs porter. Le statut d'une carte contenant une puce passive au regard des règles sur les équipements radio et les déchets électroniques reste à vérifier avec un spécialiste.

Les boosters aléatoires physiques sont légaux. En revanche, nous éviterons de vendre des récompenses numériques aléatoires échangeables contre de l'argent, qui pourraient tomber dans le cadre des jeux à objets numériques monétisables créé par la loi SREN de 2024. La valeur restera attachée à la carte physique.

L'état et les statistiques tirés au hasard pour chaque exemplaire rapprochent un peu plus nos boosters des « loot boxes » des jeux vidéo, critiquées pour leur ressemblance avec les jeux d'argent. Nous garderons donc deux limites strictes : le hasard ne porte que sur des cartes physiques vendues en booster, et aucun nouveau tirage ne pourra jamais être acheté. Par transparence, nous publierons aussi les probabilités de chaque état.

### Personnages historiques et propriété intellectuelle

En droit français, le droit à l'image s'éteint avec la personne, ce qui rend possible l'usage de figures historiques. Trois limites demeurent. Certains noms célèbres sont déposés comme marques, il faudra vérifier les bases INPI et EUIPO dans la classe des jeux et jouets. Certains pays reconnaissent des droits sur l'image d'une personne après sa mort : l'Université hébraïque de Jérusalem perçoit par exemple des redevances sur le nom et l'image d'Albert Einstein, ce qui compte si nous vendons à l'étranger. Enfin, beaucoup de portraits et de photos sont encore protégés par le droit d'auteur, donc toutes nos illustrations et modèles 3D seront des créations originales, avec une cession de droits écrite signée par chaque artiste.

Le choix des personnages pose aussi une question éthique et légale : nous exclurons les figures dont la mise en valeur pourrait relever de l'apologie de crimes contre l'humanité, et nous traiterons avec prudence les figures religieuses.

### Nos droits sur les services tiers

Comme nous vendons des biens physiques, nous ne sommes pas tenus par le système de paiement intégré d'Apple et de Google pour les achats de boosters. Nous dépendrons en revanche des conditions des boutiques d'applications, du prestataire de paiement (qui doit accepter les objets de collection) et du fournisseur de puces pour la gestion des clés.

## 3. Viabilité économique

### Modèle de revenus

Le projet gagnerait de l'argent de deux façons : la vente de boosters, en boutique et en ligne, et des éditions spéciales, comme des cartes exclusives vendues en partenariat avec des musées et des lieux historiques. Le site d'échange ne prend pas de commission : les frais du prestataire de paiement, de l'ordre de 1,5 % plus 0,25 € par paiement, seraient répercutés sur les vendeurs. Une petite commission reste une option si le site coûte plus cher que prévu.

### Le coût d'un booster

Hypothèses : un booster vendu en boutique au prix public de 6 € TTC, ou 8 € pour le format réduit du scénario C ; l'éditeur touche environ 40 % du prix hors taxes, le reste allant au distributeur et à la boutique ; une carte classique coûte 0,03 € à imprimer en grand volume ; une puce authentifiante coûte 0,30 € en grand volume, plus 0,10 € pour l'intégrer et la tester ; l'emballage coûte 0,10 €.

| Scénario | Prix public TTC | Recette éditeur | Coût de fabrication | Marge par booster |
|---|---|---|---|---|
| A. 10 cartes, toutes pucées | 6 € | 2,00 € | 4,40 € | **−2,40 €** |
| B. 10 cartes, dont 2 rares pucées | 6 € | 2,00 € | 1,20 € | **0,80 €** |
| C. 5 cartes, toutes pucées | 8 € | 2,67 € | 2,25 € | **0,42 €** |

Nous faisons le choix de pucer toutes les cartes, puisque c'est la puce qui porte l'état et les statistiques de chaque exemplaire. Le scénario B, qui ne puce que les cartes rares, n'est donc plus compatible avec le projet, et au format d'un booster classique (scénario A), ce choix fait perdre de l'argent sur chaque booster. Le scénario C, des boosters de 5 cartes toutes pucées vendus 8 €, devient notre base de travail. Sa marge reste faible et dépend fortement du prix des puces en grand volume, qu'il faudra confirmer par des devis : à 0,20 € la puce au lieu de 0,30 €, elle passerait à environ 0,92 €. L'appairage de chaque puce avec l'état de sa carte, compté ici dans le coût d'intégration, devra lui aussi être chiffré. La vente directe en ligne améliore fortement la marge, puisque l'éditeur garde tout le prix hors taxes moins les frais de paiement et d'expédition.

### Les coûts fixes du lancement

| Poste | Hypothèse | Ordre de grandeur |
|---|---|---|
| Illustrations | 40 personnages à 300 €, les cinq états obtenus par des calques d'usure communs | 12 000 € |
| Personnages animés en 3D | 10 personnages à 1 000 €, variantes d'état comprises | 10 000 € |
| Conseil juridique (marques, CGU, RGPD) | Forfait | 5 000 € |
| Tests de conformité jouet | Si le jeu vise les moins de 14 ans | 3 000 € |
| Lancement en boutique (tournois, lots, kits de démo) | Forfait | 10 000 € |
| **Total** | | **40 000 €** |

S'ajoute une première production, par exemple 10 000 boosters du scénario C pour environ 22 500 €, que l'on récupère au fil des ventes. En fonctionnement, l'hébergement des serveurs et des modèles 3D se chiffrerait en centaines d'euros par mois au démarrage (hypothèse), plus les comptes développeur Apple et Google. Le développement est porté par l'équipe pendant le cursus. Un vrai lancement commercial supposerait ensuite au moins deux ou trois salaires, ce qui change complètement l'échelle des montants.

### Le seuil de rentabilité

Avec 0,42 € de marge par booster (scénario C), il faut vendre environ 96 000 boosters pour couvrir les 40 000 € de coûts fixes, ou environ 44 000 si la puce descend à 0,20 €. Les éditions spéciales changent la donne : une carte exclusive vendue 15 € TTC en direct, avec 20 % reversés au lieu partenaire, environ 0,48 € de frais de paiement et 1 € de fabrication, rapporte environ 8,50 €. Il en faudrait environ 4 700 pour couvrir les mêmes coûts fixes.

### Financement

Un financement participatif (Ulule, Kickstarter) est le moyen classique de lancer un jeu de cartes indépendant. Il a un double intérêt pour nous : financer la première production et mesurer la demande réelle avant de produire. Les aides à l'innovation de Bpifrance et les partenariats avec des lieux historiques sont deux autres pistes.

### Cohérence entre les trois axes

Les trois axes se tiennent mutuellement. La puce authentifiante, seule à tenir la promesse anti-contrefaçon, est aussi ce qui menace la marge, d'où des boosters plus petits et plus chers que ceux des jeux établis. Viser d'abord les majeurs simplifie le RGPD et peut éviter les tests de conformité jouet, mais réduit le marché de départ. Les droits sur certains noms célèbres à l'étranger peuvent limiter les éditions spéciales internationales. Et le choix d'un registre centralisé plutôt que d'une blockchain nous éloigne du cadre des objets numériques monétisables tout en simplifiant la gestion des vols.

Les états et les statistiques propres à chaque exemplaire renforcent aussi cette cohérence. Ils justifient de pucer toutes les cartes, même si ce choix pèse sur la marge. Ils rendent le scan indispensable avant tout échange, donc la vérification d'authenticité automatique. Et ils donnent une valeur propre à chaque exemplaire dès les premiers boosters, ce qui nourrit le marché d'échange. Ils créent en revanche un risque d'équilibrage : puisque ce sont les statistiques tirées au hasard qui comptent en duel, un écart trop grand entre un exemplaire « Neuf » et un exemplaire « Dégradé » rendrait le jeu payant pour gagner. Cet écart devra donc être dosé pour que la stratégie l'emporte sur la chance au tirage.

## 4. Notre hypothèse la plus risquée

**Des joueurs de TCG actuels sont prêts à commencer une nouvelle collection, d'une marque inconnue et à un prix par carte plus élevé, parce que la puce, la réalité augmentée et les duels leur apportent ce que leurs jeux actuels n'ont pas.**

C'est le point le plus fragile, pour une raison que nous assumons : la confiance, notre réponse au problème, ne prend toute sa valeur que quand les cartes valent quelque chose à la revente, ce qui n'est pas le cas d'un jeu qui démarre. Les premiers acheteurs viendront donc pour l'expérience, et la confiance devra prendre le relais à mesure que le marché grandit.

Pour la tester, nous allons :

1. Mener des entretiens structurés, selon la méthode du Mom Test, avec des joueurs en boutique et en tournoi, centrés sur leurs comportements passés : le dernier TCG qu'ils ont commencé (Lorcana, One Piece...), pourquoi, combien ils ont dépensé les premiers mois, et la dernière fois qu'ils ont eu peur d'une arnaque ou d'une contrefaçon.
2. Observer les soirs de tournoi en boutique comment se passent les échanges et les reventes.
3. Interroger des gérants de boutique sur les lancements de nouveaux jeux qui ont marché ou échoué, et sur leurs propres problèmes de vol et de contrefaçon.
4. Mesurer l'intérêt réel via notre page vitrine, avec une liste d'attente et une intention d'achat à prix affiché.

Nos critères de décision sont fixés avant les entretiens, dans `field-evidence/guide-entretien.md`. Si moins d'un tiers des joueurs interrogés évoque spontanément une peur ou une mauvaise expérience liée aux contrefaçons et aux arnaques, ou si moins d'un quart a commencé un nouveau TCG ces deux dernières années, ou si aucun n'a jamais essayé un jeu d'un éditeur peu connu, nous réorienterons le projet. Une piste de pivot est déjà identifiée : proposer notre système de puce et de registre de propriété comme service à des éditeurs de TCG indépendants, plutôt que de lancer notre propre jeu.

## Sources

- [Stickers NFC NTAG 424 DNA, Shop NFC](https://shopnfc.com/en/nfc-stickers/487-nfc-stickers-ntag424-dna-d22mm.html) (prix et fonctionnement anti-clonage)
- [Cartamundi et le projet PING, Printed Electronics Now](https://www.printedelectronicsnow.com/contents/view_online-exclusives/2015-06-03/cartamundi-sees-ping-project-as-opening-doors-for-nfc-in-gaming/)
- [Smartrac et Cartamundi, RFID Journal](https://rfidjournal.com/?p=76218)
- [Nouveau règlement européen sur la sécurité des jouets 2025/2509, Noerr](https://www.noerr.com/en/insights/new-european-toy-safety-regulation-2025-2509-comes-into-force-key-points-at-a-glance)
- [Droits sur le nom et l'image d'Einstein, Gigazine](https://gigazine.net/gsc_news/en/20220519-einstein-likeness-commercialise-hebrew-university)
- [Guide nouvel utilisateur, Cardmarket](https://help.cardmarket.com/en/new-user-guide)
