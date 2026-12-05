# Cadrage du projet

*Jeu de cartes historiques connecté, ἱστορία TCG. Version de travail du 5 décembre 2026.*

> Ce document part de nos discussions informelles avec des joueurs et de cas publics documentés. Les points marqués **[à valider terrain]** seront confirmés ou corrigés par les entretiens et observations consignés dans `docs/ideation/field-evidence/`, référencés ici sous la forme `[FE-xx]`.

## Le problème

Les cartes à collectionner vivent un boom en France. Selon le baromètre Circana, les ventes de cartes stratégiques, portées par Pokémon et Magic, ont progressé de 118 % entre janvier et juillet 2025, et le marché français du TCG est estimé entre 280 et 320 millions d'euros en 2025. Avec ce boom, une carte devient un objet de valeur que l'on échange et revend entre particuliers, en boutique, sur Cardmarket, Vinted, Leboncoin ou Whatnot.

Le problème, c'est qu'une carte physique ne porte aucune preuve de son authenticité ni de son propriétaire. L'acheteur doit faire confiance à des photos, à des avis et à la bonne foi du vendeur. Les cas d'abus se multiplient : un collectionneur marseillais a perdu 5 000 € auprès d'un vendeur Whatnot qui affichait plus de 2 000 ventes, un fraudeur du Calvados revendait entre 1 500 et 2 000 € des coffrets japonais dont il avait remplacé le contenu par des cartes sans valeur, et de faux boîtiers de gradation se vendent quelques euros en ligne. Le vol suit la même logique : en août 2026, une boutique de Bourgoin-Jallieu s'est fait voler près de 80 000 € de cartes Pokémon, qui pourront être revendues sans laisser de trace.

La seule preuve reconnue aujourd'hui est la gradation par un organisme comme PSA, CGC ou PCA. Elle est payante, prend du temps, ne vaut le coup que pour les cartes chères, et ses boîtiers sont eux-mêmes contrefaits.

Nous formulons donc le problème ainsi : **les joueurs de TCG qui échangent et revendent leurs cartes n'ont aucun moyen simple de prouver qu'une carte est authentique et qu'elle appartient bien à celui qui la propose, ce qui les expose aux contrefaçons, aux arnaques et au recel de cartes volées.** [à valider terrain, FE-xx]

S'y ajoute une frustration secondaire : une collection physique ne sert qu'autour d'une table. On ne peut jouer qu'avec quelqu'un assis en face, et le suivi de sa collection se fait à la main, dans un tableur ou dans une appli séparée. [à valider terrain, FE-xx]

## Personas

### Cible prioritaire : le joueur qui échange et revend

Lucas a 23 ans. Il joue à un ou deux TCG (Pokémon, One Piece) et se rend en boutique le vendredi soir pour les tournois. Il ouvre régulièrement des boosters, trie ses doubles, en échange avec les habitués de la boutique et revend le reste en ligne pour financer ses achats. Pour se protéger, il demande des photos ou des vidéos, regarde les avis des vendeurs, privilégie la remise en main propre et utilise le service de tiers de confiance de Cardmarket, qui bloque le paiement jusqu'à la réception. Pour ses cartes les plus chères, il envisage la gradation.

Ces parades ont toutes une faille. Les photos se truquent, un vendeur bien noté peut arnaquer, le tiers de confiance de Cardmarket garantit l'envoi mais ne vérifie pas l'authenticité de la carte, la remise en main propre limite les échanges à son entourage, et la gradation coûte trop cher pour la plupart de ses cartes. [à valider terrain, FE-xx]

Nous ciblons ce segment en premier car c'est lui qui ressent le problème le plus fortement, il achète lui-même ses cartes, il fréquente déjà les boutiques qui seront notre premier canal de distribution, et en visant les majeurs nous évitons au démarrage les contraintes liées aux mineurs.

### Cible secondaire : le passionné d'histoire

Claire a 32 ans. Elle regarde des vidéos de vulgarisation historique, visite des musées et joue à des jeux de société entre amis. Pour assouvir sa curiosité de façon ludique, elle a aujourd'hui le choix entre des jeux d'ambiance comme Timeline, des jeux vidéo historiques ou des contenus passifs (livres, vidéos, podcasts). Aucun ne lui propose à la fois une collection à construire, de la stratégie et de vraies figures historiques.

Soyons honnêtes : chez Claire, il s'agit plus d'une envie que d'une douleur. Ce segment ne fonde pas le problème, mais il élargit le marché au-delà des joueurs de TCG et donne au projet une dimension culturelle qui ouvre des partenariats avec des musées et des lieux historiques. [à valider terrain, FE-xx]

## Proposition de valeur

Notre concept est un jeu de cartes à collectionner physiques à l'effigie de personnages historiques, classés par catégories (écrivains, chevaliers, génies, souverains...). Chaque carte contient une puce NFC sécurisée, conçue pour ne pas pouvoir être clonée, qui porte aussi son état et ses statistiques. L'étude de faisabilité montre que ce choix impose des boosters plus petits et plus chers que ceux des jeux établis. Une application mobile, accompagnée d'un site d'échange, offre :

- un **scan d'authenticité** qui confirme en quelques secondes qu'une carte est officielle ;
- un **historique de la carte**, qui garde la trace de ses propriétaires successifs ;
- un **échange sécurisé** : lors d'un échange en face à face ou d'une vente sur le site, la propriété est transférée dans l'application au moment de la transaction ;
- le **signalement des cartes volées**, qui bloque leur transfert dès qu'elles sont scannées ;
- des **duels** à la même table, avec l'application qui arbitre et anime le combat, ou en ligne avec ses cartes scannées, avec des bonus de synergie entre personnages liés par l'histoire ;
- la **réalité augmentée** : en visant sa carte, on voit le personnage apparaître et s'animer, y compris pendant les duels ;
- un **classeur numérique** par catégories et un **mode campagne** qui fait rejouer de grands moments de l'histoire.

**Chaque exemplaire est unique.** Les statistiques d'une carte ne sont pas imprimées dessus : elles ne se révèlent qu'en la scannant avec son téléphone, et deux cartes Napoléon n'ont donc pas forcément les mêmes. Chaque exemplaire reçoit à sa fabrication l'un des cinq états suivants : « Neuf », « Quasi neuf », « Patiné », « Usé » ou « Dégradé ». Cet état est imprimé sur la carte elle-même, dont l'illustration est plus ou moins marquée par le temps, et il se voit aussi sur le personnage en réalité augmentée. Les statistiques de l'exemplaire sont tirées au hasard dans une fourchette qui dépend de son état : un Napoléon « Dégradé » est moins fort qu'un Napoléon « Neuf », et ce sont bien ces statistiques qui comptent en duel. Une fois fixés, l'état et les statistiques ne changent plus jamais, puisque nos cartes n'évoluent pas avec les parties.

Ce mécanisme sert directement notre promesse de confiance. Comme la valeur d'une carte ne se voit pas à l'œil nu, scanner devient un réflexe avant chaque échange, et c'est ce même scan qui vérifie l'authenticité et le propriétaire. Une contrefaçon, même parfaite à l'œil, n'a aucune statistique dans l'application et ne vaut donc rien pour qui la scanne, et l'état affiché à l'écran doit correspondre à celui imprimé sur la carte. Enfin, chaque exemplaire a sa propre valeur : un Napoléon « Neuf » sera plus recherché qu'un Napoléon « Usé », ce qui donne envie de collectionner, de comparer et d'échanger.

Le bénéfice opérationnel pour Lucas est de pouvoir prouver en un scan qu'une carte est authentique et à qui elle appartient, sans passer par une gradation payante et longue, et d'échanger avec un inconnu sans risque de recevoir une contrefaçon. Une carte volée perd sa valeur de revente puisqu'elle est signalée au premier scan. En prime, sa collection physique devient jouable à distance et prend vie en réalité augmentée.

Un point de lucidité : au lancement, nos cartes n'auront pas encore de valeur de revente, donc pas de contrefaçons. La confiance est ce qui rendra notre marché sain à mesure qu'il grandit, mais ce qui fera acheter les premiers boosters, ce sont la réalité augmentée, les duels et l'univers historique. Les états des exemplaires peuvent toutefois accélérer les choses, en rendant certaines cartes recherchées dès les premiers boosters. Cette tension est au cœur de notre hypothèse la plus risquée (voir `feasibility.md`).

## Alternatives existantes

| Alternative | Ce qu'elle apporte | Où elle échoue pour nos personas | Pourquoi on l'utilise quand même |
|---|---|---|---|
| TCG établis (Pokémon, Magic, One Piece, Lorcana) | Univers connus, communautés et tournois massifs | Aucune preuve d'authenticité ni de propriété sur la carte, contrefaçons répandues | Ce sont les jeux auxquels tout le monde joue, et leurs cartes ont une vraie valeur de revente |
| Cardmarket | Le plus gros catalogue européen, des prix de référence, un tiers de confiance pour les commandes de plus de 25 € | Garantit l'envoi mais pas l'authenticité, litiges gérés au cas par cas | Incontournable pour trouver une carte précise au bon prix |
| Vinted, Leboncoin, Whatnot | Revente rapide et locale, grosse audience | Arnaques documentées (colis vides, cartes remplacées), aucune vérification des cartes | Simples, gratuits ou peu chers pour le vendeur, et le public y est |
| Gradation (PSA, CGC, PCA) | Seule preuve d'authenticité reconnue, carte protégée dans un boîtier scellé | Payante, longue, réservée aux cartes chères, faux boîtiers en circulation | Aucune autre preuve n'est acceptée par les acheteurs |
| Applis de suivi de collection et tableurs | Inventaire et estimation de la valeur | Saisie manuelle, aucun lien avec la carte physique réelle | Gratuits et suffisants pour un inventaire |
| Pokémon TCG Pocket | Collection et duels 100 % numériques, plus de 150 millions de téléchargements en moins d'un an | Pas d'objet physique, cartes impossibles à revendre | Gratuit, instantané, et porté par la licence Pokémon |
| Courtyard | Cartes physiques gradées stockées dans un coffre, propriété représentée par un jeton numérique | La carte reste au coffre et ne se joue pas, univers crypto qui rebute beaucoup de joueurs | Liquidité instantanée pour les cartes de grande valeur |
| Cartes NFC passées (IC Carddass Dragon Ball, FusionPlay Heroes) | Fusion de la carte physique et du jeu numérique | Pensées pour le jeu, pas pour la confiance, et aucune n'a percé à grande échelle | Peu ou plus utilisées aujourd'hui |
| Jeux historiques (Timeline, jeux vidéo historiques) | Apprendre l'histoire en s'amusant | Pas de collection ni de dimension d'échange | Accessibles, rapides à prendre en main |

Ce tableau montre un espace libre : aucune alternative ne relie à la fois la carte physique, la preuve d'authenticité, la propriété et le jeu.

## Sources

- [Baromètre Circana janvier à juillet 2025, relayé par Yoganoel](https://www.yoganoel.com/blog/chiffres-marche-du-jouet-3/barometre-janvier-juillet-2025-134)
- [Comprendre le marché du TCG en France, SRTCG](https://srtcg.org/comprendre-le-marche/) (estimation, pas de donnée publique consolidée)
- [Arnaques aux cartes Pokémon, Stéphane Larue, juin 2025](https://stephanelarue.com/arnaques-aux-cartes-pokemon-le-phenomene-descroquerie-qui-prend-de-lampleur-dans-lunivers-des-collectionneurs/)
- [Acheter des cartes Pokémon gradées en France, Cards'n Packs](https://www.cardsnpacks.com/blog/acheter-cartes-pokemon-gradees-france/)
- [Vol de 80 000 euros de cartes Pokémon en Isère, Brut, août 2026](https://www.brut.media/fr/articles/france/justice-faits-divers/vol-de-80-000-euros-de-cartes-de-collection-pokemon-dans-un-magasin-en-isere)
- [Guide nouvel utilisateur, Cardmarket](https://help.cardmarket.com/en/new-user-guide)
- [Pokémon TCG Pocket dépasse 150 millions de téléchargements, PocketGamer.biz](https://www.pocketgamer.biz/pokmon-tcg-pocket-surpasses-150m-downloads-in-under-a-year)
- [Courtyard, Polygon](https://www.polygon.technology/blog/tokenization-spotlight-courtyard-io-puts-analog-collectibles-like-pokemon-cards-onchain)
- [IC Carddass Dragon Ball, Otaku Mode](https://otakumode.com/news/55ade2ae6f0f6c427a289cda/World-First!-Battle-in-the-Digital-World-%E2%80%9CIC-Carddass-Dragon-Ball%E2%80%9D-Releases-Sept-19)
- [FusionPlay Heroes, ModDB](https://www.moddb.com/games/fusionplay-heroes/presskit)
