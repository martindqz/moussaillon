![Moussaillon, l'école des pirates](Docs/banniere.webp)

# Moussaillon

**Escape game coopératif à deux sur mobile, développé avec Unity 6 dans le cadre d'un projet universitaire.**

Le sujet imposait un jeu mobile en réseau qui utilise les capteurs du téléphone. J'en ai fait un jeu complet : deux moussaillons parcourent une île et doivent réussir ensemble les épreuves de l'école des pirates pour embarquer sur leur premier navire.

**Envie d'essayer ?** Une version Mac est disponible dans la [release v1.0](https://github.com/martindqz/moussaillon/releases/tag/v1.0) (deux Mac et une connexion internet nécessaires).

<!-- Vidéo : sur github.com, éditer ce fichier et glisser ici l'extrait (moins de 10 Mo) -->

<!-- Captures : remplacer par les vraies images
<p>
  <img src="Docs/captures/menu.png" width="24%">
  <img src="Docs/captures/ile.png" width="24%">
  <img src="Docs/captures/quiz.png" width="24%">
  <img src="Docs/captures/badges.png" width="24%">
</p>
-->

---

## Le jeu

1. **Le quiz** : vrai ou faux sur les pirates, avec des buzzers. Le professeur explique chaque réponse. Les questions sont chargées depuis un serveur.
2. **L'épreuve sportive** : trois défis réalisés pour de vrai avec le téléphone, détectés par l'accéléromètre : sauter, secouer, rester immobile.
3. **La carte au trésor** : gameplay asymétrique. Un joueur monte à la vigie avec la carte et guide l'autre, qui fouille les cachettes du village.
4. **La fin** : les deux joueurs embarquent, puis une cinématique montre le bateau qui part au large.

Le jeu propose aussi 3 niveaux de difficulté (Facile, Normal, Pirate) et 6 badges à collectionner.

## Fonctionnalités techniques

- **Multijoueur en ligne** : un joueur crée la partie, l'autre la rejoint avec un code. La connexion passe par Unity Relay : pas de serveur à héberger ni de port à ouvrir.
- **Hôte qui fait autorité** : les clients envoient leurs actions par RPC ; l'hôte vérifie, décide (réponses, objectifs, badges) et partage le résultat par RPC ou NetworkVariable.
- **Capteurs** : détection des sauts, des secousses et de l'immobilité à partir de l'accéléromètre, avec des seuils réglables. Sur ordinateur, la barre d'espace simule les gestes.
- **Contenu modifiable à distance** : les questions du quiz sont un JSON stocké dans Unity Remote Config. On les change sans republier l'application ; si le serveur ne répond pas, le jeu garde les questions intégrées.
- **Gestion des déconnexions** : si l'hôte quitte ou si le réseau coupe, le joueur restant quitte proprement la session et revient au menu avec un message.
- **Personnages générés par code** : les 6 personnages, leurs animations et plusieurs décors sont construits par des scripts Python pour Blender (`Tools/Blender`, environ 4 800 lignes).
- **Contrôles adaptés** : joystick et boutons tactiles sur mobile, clavier et souris sur ordinateur, avec l'Input System de Unity.

## Architecture réseau

```
        ┌──────────────────────── SERVICES UNITY (cloud) ───────────────────────┐
        │  Authentication       Sessions            Relay         Remote Config │
        │  compte anonyme       code de partie      transporte    questions du  │
        │                                           les messages  quiz (JSON)   │
        └──────────▲──────────────────▲──────────────▲──▲──────────────▲────────┘
                   │                  │              │  │              │
   ┌───────────────┴───────────────┐  │              │  │  ┌───────────┴──────────────────┐
   │ TÉLÉPHONE HÔTE                │◄─┴── via Relay ─┘  └─►│ TÉLÉPHONE CLIENT             │
   │ serveur de jeu + joueur 1     │                       │ joueur 2                     │
   │ valide et décide              │                       │ envoie ses actions, affiche  │
   └───────────────────────────────┘                       └──────────────────────────────┘
```

Toutes les interactions suivent le même schéma :

```
JOUEUR (hôte ou client)                           HÔTE (serveur de jeu)

1. InteractionJoueur trouve l'objet visé
2. Interactable.Interagir()
     │
     └── InteragirRpc [SendTo.Server] ──────────► 3. SurInteraction(clientId)
                                                     redéfinie par chaque classe :
                                                     vérifie et décide
                                                     │
4. Affiche le résultat ◄── RPC ou NetworkVariable ───┘
```

Les déplacements sont synchronisés par `NetworkTransform` : chaque joueur fait autorité sur son propre personnage, et l'autre téléphone interpole sa position.

## Stack technique

| Rôle                 | Technologie                                                    |
| -------------------- | -------------------------------------------------------------- |
| Moteur               | Unity 6 (6000.3), C#                                           |
| Rendu                | Universal Render Pipeline (URP)                                |
| Réseau               | Netcode for GameObjects 2.13                                   |
| Connexion            | Unity Authentication, Multiplayer Services (Sessions) et Relay |
| Contenu serveur      | Unity Remote Config                                            |
| Entrées              | Input System (tactile, clavier, souris, accéléromètre)         |
| Tests à deux joueurs | Multiplayer Play Mode                                          |
| Modélisation         | Blender, scripts Python (`bpy`)                                |

## Organisation du code

```
Assets/_Project/
  Scenes/         01_Menu (connexion), 02_Ile (le jeu)
  Scripts/        38 scripts C#, environ 2 500 lignes
    Reseau/       sessions Relay, apparition des joueurs, déconnexions
    Interaction/  objets interactifs (Interactable) et PNJ
    Epreuves/     quiz, sport, carte au trésor, fin, badges
    Capteurs/     détection des gestes avec l'accéléromètre
    Joueur/       déplacement, regard, animation, vigie
    Controles/    lecture des entrées
    Core/         difficulté, badges, données du serveur
    UI/           popups, bandeau, écran des badges, joystick
    Editor/       outils de l'éditeur
  Prefabs/  Art/  Audio/  Settings/
Tools/Blender/    génération des personnages, des animations et des décors
Docs/             questions du quiz (JSON publié sur Remote Config)
```

## Ouvrir le projet

Ce dépôt ne contient pas les assets payants. L'île et ses décors viennent du pack _Low Poly Tropical Island_ (JustCreate, Unity Asset Store), dont la licence interdit la redistribution. Sans ce pack, le projet s'ouvre et le code se lit, mais l'île apparaît vide et les personnages, qui utilisent la texture palette du pack, s'affichent sans leurs couleurs.

1. Ouvrir le projet avec **Unity 6000.3** depuis Unity Hub.
2. Pour retrouver l'île : acheter le pack et l'importer dans `Assets/ThirdParty/TropicalEnvironment`.
3. Lier le projet à un projet Unity Cloud (Relay et Remote Config), puis publier `Docs/quiz_remote_config.json` sous la clé `quiz`.
4. Tester à deux dans l'éditeur : **Window → Multiplayer → Multiplayer Play Mode**.

## Limites connues

- **Pas de serveur dédié** : la partie tourne sur le téléphone de l'hôte. S'il quitte, la partie s'arrête pour les deux joueurs.
- **Gestes comptés sur le client** : le nombre de sauts est compté sur le téléphone du joueur et l'hôte ne peut pas le vérifier.
- **Plateformes testées** : iPhone et Mac. Le jeu n'a pas été testé sur Android.

## Crédits

- Île et décors : _Low Poly Tropical Island_, JustCreate (Unity Asset Store), non inclus
- Tableau : _Blackboard_ par jeremy, CC BY 3.0, via Poly Pizza
- Musique du jeu : _Bosun Bill_ par Kevin MacLeod (incompetech.com), CC BY 4.0
- Musique du menu : _Life as a Pirate_ par Dominik Hauser, non incluse
- Polices : _Pirata One_ et _Baloo 2_, SIL Open Font License
- Personnages, décors, carte, pictogrammes et badges : créés pour le projet

## Licence

Le code (scripts C# et Python) est distribué sous licence [MIT](LICENSE). Les assets tiers restent sous leur licence d'origine, indiquée dans les crédits.
