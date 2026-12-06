# ♟️ HalloweenChess — Jeu d'échecs 3D avec intelligence artificielle

**HalloweenChess** est un jeu d'échecs en 3D développé avec **Unity, C# et Universal Render Pipeline (URP)** dans le cadre d'un projet académique à **ESIEE Paris**.

Le joueur affronte une **intelligence artificielle** dans l'un des deux environnements proposés : un salon d'échecs **Classique** ou une crypte **Halloween**. Le jeu associe les règles traditionnelles des échecs à des décors 3D, des animations et des effets visuels propres à chaque ambiance.

Le projet a été réalisé en équipe par **Kadir Ersoy, Lucas Pokrywa, Valentin Hodonou et Micael Febras Fragoso Carmona**.

## 🎮 Les trois scènes du jeu

| Scène | Description |
|---|---|
| `MainMenu.unity` | Menu principal : choix du décor, de la difficulté de l'IA et du camp (Blancs, Noirs ou Aléatoire). |
| `ChessGame_Classique.unity` | Échiquier traditionnel dans un salon privé, avec mobilier, boiseries et éclairage chaleureux. |
| `ChessGame_Halloween.unity` | Échiquier fantastique dans une crypte gothique, avec runes, bougies, fantômes et alien représentant l'adversaire. |

## ✨ Fonctionnalités principales

### ♟️ Jeu d'échecs

- Partie en solo contre une **IA intégrée**, qui joue automatiquement à son tour.
- Sélection et déplacement des pièces à la souris, avec indication des déplacements possibles.
- Choix du camp : **Blancs**, **Noirs** ou **Aléatoire** ; orientation du plateau adaptée au camp sélectionné.
- Gestion des captures, du roque, de la prise en passant, de l'échec, du mat et du pat.
- Promotion automatique des pions en dames.
- Gestion de plusieurs situations de partie nulle : répétition de position, règle des 75 coups et cas de matériel insuffisant reconnus par le jeu.
- Import et export de positions au format **FEN** pour tester des situations particulières.

### 🤖 Intelligence artificielle

L'IA dispose de plusieurs niveaux de difficulté, définis par une profondeur maximale de recherche et un temps de réflexion par coup.

| Difficulté | Profondeur maximale | Budget par coup |
|---|---:|---:|
| Facile | P5 | 1 000 ms |
| Moyen | P6 | 2 000 ms |
| Difficile | P7 | 5 000 ms |
| Expert | P8 | 25 000 ms |

Les profondeurs sont exprimées en **demi-coups**. Un mode **Personnalisé** permet de modifier ces limites.

Le moteur repose notamment sur une recherche **Negamax avec élagage alpha-bêta**, un **approfondissement itératif**, une **table de transposition** et une **recherche de quiétude**. Le projet comprend également un second mode moteur exploitant une génération progressive des coups et une représentation hybride avec **bitboards**.

### 🏛️ Environnements 3D et animations

- Deux directions artistiques distinctes, accessibles depuis le même menu.
- Génération procédurale de plusieurs éléments des plateaux et des environnements à l'aide de **meshes construits en C#**.
- Création de la salle classique : table, parquet, tapis, murs, bibliothèques, boiseries et décorations.
- Création de la salle Halloween : architecture gothique, crypte, éléments occultes et décors de pierre.
- Effets d'ambiance : **runes, bougies animées, fantômes et éclairages adaptés aux scènes**.
- Utilisation de **quaternions** pour orienter et animer certains éléments, notamment les fantômes.
- Travail sur les matériaux, les effets visuels URP et les performances de l'environnement.

### 👽 Alien du mode Halloween

Dans la scène Halloween, un **alien représente visuellement le bot adverse** :

- Il surgit au début de la partie.
- Il réagit aux captures de pions du joueur par des grognements.
- Il subit les conséquences des événements de la partie et meurt lorsque le joueur remporte la partie par **échec et mat**.

Cette mécanique donne une dimension plus vivante à l'adversaire sans modifier les règles des échecs.

## 🎮 Contrôles

| Commande | Action |
|---|---|
| **Clic gauche** | Sélectionner une pièce puis une case autorisée pour la déplacer. |
| **Échap** ou bouton **Menu** | Revenir au menu principal pendant une partie. |
| **Icône haut-parleur** | Activer ou couper la musique ; survoler pour régler le volume. |

Dans le menu principal, le joueur choisit son **environnement**, sa **difficulté** et son **camp** avant de lancer une partie.

## 👥 Équipe et contributions

Le projet a été développé à quatre, avec une répartition du travail entre **environnements**, **moteur d'échecs et IA**, **modélisation 3D** et **interactions avec l'alien**.

### Kadir Ersoy — Environnements 3D, maillage procédural et effets visuels

- Conception et réalisation des scènes **Classique** et **Halloween**.
- Création des échiquiers et de leur structure 3D, notamment au moyen de **génération de meshes procéduraux**.
- Développement des décors et des salles entourant les plateaux : mobilier du salon, architectures gothiques, sols, murs et éléments décoratifs.
- Programmation et intégration des **animations d'ambiance** : fantômes, bougies, runes et effets magiques.
- Utilisation des **quaternions** pour gérer l'orientation et certains déplacements des fantômes.
- Mise en place des matériaux, de l'éclairage et des effets visuels avec **URP**.
- Travail sur les indicateurs visuels de tour, notamment à travers l'éclairage et les bougies.
- Optimisation des décors, en particulier la génération des objets et le nombre de sources lumineuses.

### Lucas Pokrywa — Moteur d'échecs et intelligence artificielle

- Développement du **moteur du jeu** et de la gestion des parties.
- Implémentation des **règles des échecs**, des coups légaux et des conditions de fin de partie.
- Développement de l'**IA adverse** et de ses différents niveaux de difficulté.
- Implémentation et optimisation des algorithmes de recherche : **Negamax, alpha-bêta, approfondissement itératif, table de transposition et recherche de quiétude**.
- Mise en place des modes de moteur, notamment l'approche avec **bitboards**.
- Gestion des positions **FEN** et développement d'outils de vérification des règles et de **benchmarks IA**.

### Valentin Hodonou — Pièces d'échecs, règles du jeu et menu de démarrage

**Modélisation des pièces**

- Modélisation sous **Blender** des pièces 3D destinées aux deux environnements.
- Création des pièces du mode **Classique**, dans un style traditionnel.
- Création des pièces du mode **Halloween**, avec une direction artistique adaptée à la crypte.
- Travail sur la forme, les proportions et l'identité visuelle des modèles destinés à être intégrés à Unity.

**Intégration des pièces dans le jeu**

- **Placement des pièces sur l'échiquier** généré par **meshes procéduraux** : les modèles 3D importés sont instanciés sur la même grille que les cases du plateau, puis automatiquement mis à l'échelle, centrés sur leur case et posés sur la surface des cases (`ChessPieceSpawner`).
- Choix automatique du jeu de pièces selon la scène : pièces classiques sur le plateau `ChessGame_Classique`, pièces Halloween sur le plateau `ChessGame_Halloween`.
- Ajout d'un **thème de pièces** (Classique / Halloween) réglable dans l'inspecteur : changer de thème réassigne automatiquement les douze modèles.

**Règles du jeu**

- Création des **règles du jeu** : déplacements acceptables et autorisés pour chaque pièce, logique de **tour par tour** et **conditions de victoire**.

**Menu de démarrage**

- Création du **menu de démarrage** stylisé (`MainMenu`), qui permet de choisir le mode de jeu (Classique ou Halloween) et de lancer la partie.
- Interface entièrement **générée par le code C#**, sur le même principe que les générateurs procéduraux du plateau : formes arrondies et dégradés créés sous forme de textures à l'exécution.
- **Fond animé** : damier qui défile lentement, particules scintillantes qui s'élèvent, halo lumineux et titre qui pulse doucement.
- **Ambiance adaptée au mode sélectionné** : les couleurs du menu basculent progressivement entre le doré du mode Classique et l'orange et violet du mode Halloween.
- Cartes de sélection du mode, illustrées par un petit damier aux couleurs de chaque thème.
- **Transitions** : fondus au noir au démarrage et au lancement de la partie, transitions animées entre les écrans.
- **Effets sur les boutons** (`MenuBouton`) : agrandissement et bordure lumineuse au survol, pulsation de l'option sélectionnée.
- Navigation à la **souris**, au **clavier** et à la **manette** (Échap ou bouton B pour revenir en arrière).
- Message d'erreur affiché dans le menu si une scène de jeu est absente du build.

**Liaison entre le menu et les parties**

- Création de la classe `GameSettings`, qui associe chaque mode à sa scène et gère le retour au menu.
- **Sauvegarde du mode choisi** (PlayerPrefs) pour le retrouver au lancement suivant.
- Première version du menu intégrant un emplacement réservé au **choix de la difficulté de l'IA** (verrouillé en attendant que l'IA joue), depuis remplacé par l'implémentation de Lucas.
- Ajout de la touche **Échap** et du bouton **Menu** en partie : dans la première version, ils ramenaient directement au menu principal ; Lucas les a ensuite transformés pour ouvrir un menu pause.

**Outil éditeur**

- Script `MenuBuildSettings`, qui vérifie au démarrage d'Unity que le menu et les deux scènes de jeu sont présents dans les Build Settings, le menu en premier. La vérification est aussi accessible depuis le menu Unity **Chess 3D → Vérifier les scènes du build**.

### Micael Febras Fragoso Carmona — Alien et interactions avec la partie

- Implémentation de l'**alien** dans le mode Halloween, en tant que représentation du bot adverse.
- Mise en place de son **apparition au début de la partie**.
- Développement des réactions et des **grognements** de la créature lors des captures de pions.
- Gestion des dégâts et de la **mort de l'alien** lorsque le joueur remporte la partie par échec et mat.
- Liaison de ces comportements aux événements de la partie d'échecs.

## 🛠️ Technologies utilisées

- **Unity 6 / Unity 6.3 LTS** — Moteur de jeu 3D (version indiquée dans `ProjectSettings/ProjectVersion.txt`).
- **C#** — Gameplay, IA, génération procédurale, animations et interactions.
- **Universal Render Pipeline (URP)** — Rendu des scènes, matériaux et éclairages.
- **Unity Mesh API** — Création de géométries et de décors procéduraux.
- **Quaternions et transformations 3D** — Orientation et animations des objets.
- **Blender** — Modélisation des pièces d'échecs.
- **Unity UI / TextMesh Pro** — Menus et interfaces.
- **Git / GitHub** — Gestion de versions et collaboration.

## 🚀 Installation et lancement

### Prérequis

- **Unity Hub**.
- La version de Unity précisée dans `ProjectSettings/ProjectVersion.txt` (le README initial du projet indique `6000.3.11f1`).
- Un ordinateur compatible avec un projet Unity 3D utilisant URP.

### Depuis le code source

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/LucasPokrywa/Chess-3D.git
   ```

2. Ouvrir **Unity Hub** et ajouter le dossier cloné contenant `Assets`, `Packages` et `ProjectSettings`.
3. Ouvrir le projet avec la version de Unity attendue et laisser les ressources s'importer.
4. Ouvrir la scène :

   ```text
   Assets/Scenes/MainMenu.unity
   ```

5. Cliquer sur **Play**, puis sur **JOUER** dans le menu principal.
6. Choisir le décor, la difficulté et le camp pour commencer la partie.

### Créer un exécutable

Dans Unity, ouvrir **File → Build Profiles**, sélectionner la plateforme souhaitée et vérifier l'ordre des scènes :

1. `MainMenu`
2. `ChessGame_Classique`
3. `ChessGame_Halloween`

Lancer ensuite **Build** ou **Build And Run**.

## 📁 Structure du projet

| Emplacement | Rôle |
|---|---|
| `Assets/Scenes/` | Les trois scènes : menu, Classique et Halloween. |
| `Assets/Scripts/Menu/` | Menu principal, choix des modes et lancement des parties. |
| `Assets/Scripts/Pieces/` | Gestion de la partie, pièces et déplacements. |
| `Assets/Scripts/Regles/` | Règles des échecs, validation des coups et FEN. |
| `Assets/Scripts/IA/` | Algorithmes de l'IA et paramètres de difficulté. |
| `Assets/Scripts/Board/` | Plateaux, décors procéduraux et effets d'ambiance. |
| `Assets/Scripts/Audio/` et `Assets/Sounds/` | Gestion de la musique et ressources sonores. |
| `Assets/Model/` et `Assets/Materials/` | Modèles 3D et matériaux. |
| `Assets/Editor/` et `Benchmarks/` | Outils de vérification et mesures de performances de l'IA. |

## 🧪 Vérifications et tests

Le projet comprend des outils disponibles dans l'éditeur Unity pour :

- Vérifier les **règles** et l'import/export **FEN**.
- Tester le tri des coups, la table de transposition et la recherche de quiétude.
- Contrôler l'évaluation incrémentale et les compteurs de l'IA.
- Comparer les moteurs avec des **benchmarks** à profondeur fixe ou à budget de temps donné.

Les résultats sont consultables dans la **Console** de Unity. Pour davantage de détails, voir `FEN.md`, `BENCHMARK_IA.md` et les relevés du dossier `Benchmarks/IA/`.

## 🎨 Assets, musique et crédits

Les environnements et les scripts spécifiques au projet ont été créés et assemblés pour **HalloweenChess**. Les modèles des pièces d'échecs ont été travaillés sous **Blender**.

La bande sonore comprend notamment le **Nocturne op. 9 n° 2** de Chopin. L'œuvre musicale est dans le domaine public, mais **l'enregistrement utilisé** peut relever de droits distincts. Les modèles, textures, sons et autres ressources provenant de tiers restent soumis à leurs licences respectives.

## 📜 Licence

Le code du dépôt est distribué sous licence **GNU AGPL v3**, conformément au fichier `LICENSE` du projet. Les ressources tierces conservent leurs propres conditions d'utilisation.

## 🎓 Contexte académique

Projet réalisé en équipe dans le cadre de notre formation d'ingénieur à **ESIEE Paris**.

Il nous a permis de mettre en pratique plusieurs notions étudiées pendant le cursus : **programmation C#**, **maillage procédural**, **transformations et quaternions**, **intelligence artificielle**, **modélisation 3D** et **développement collaboratif**. La répartition des responsabilités a aussi demandé de coordonner l'intégration du moteur de jeu, des pièces 3D, des environnements et des animations pour aboutir à un jeu cohérent.
