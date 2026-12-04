# Code secret

Jeu solo de déduction destiné aux personnes qui veulent résoudre un code de quatre couleurs en dix essais. Inspiré du Mastermind, il est réalisé avec Codex pour le cours. Le **jalon 1 du 20 novembre reste conservé** ; le développement courant ajoute l’API commune 0.2 pour la suite du projet.

- Dépôt : [amelieheg/code_secret_1](https://github.com/amelieheg/code_secret_1).
- Application : [jouer à Code secret](https://amelieheg.github.io/code_secret_1/).
- Version remise à J1 : [tag jalon-1](https://github.com/amelieheg/code_secret_1/tree/jalon-1), conservé au commit dc50a1d. L’API 0.2 est ajoutée après cette version.

## Comprendre les modifications quand on débute

Le [guide pour comprendre le projet et le rendu](docs/COMPRENDRE-JALON-1.md) explique le rôle de chaque fichier, les changements, les commits et les trois liens à transmettre. Il contient aussi un tableau qui associe chaque exigence du 20 novembre à sa preuve. Les [changements du 18 novembre](docs/CHANGEMENTS-18-NOVEMBRE.md) sont expliqués séparément.

Les changements principaux sont :

- Création du jeu : choix des couleurs, dix essais, historique, indices et fin de partie.
- Séparation des règles et de l’écran : les calculs sont dans game.js ; les clics et l’affichage dans app.js.
- Correction mobile : la légende des indices reste visible sur petit écran.
- Ajout des tests : ils vérifient notamment les répétitions et la victoire au dixième essai.
- Documentation et publication : README pour les lecteurs, AGENTS.md pour Codex, dépôt GitHub et site jouable séparés de l’ancien test.

Pour J1, la version jalon-1 a été actualisée le 19 novembre avec le README allégé, le guide et les tests de l’atelier 5. Le développement du 25 novembre complète ensuite le moteur et l’interface pour l’API 0.2, sans déplacer ce tag. Le [contrôle de remise du 19 novembre](docs/preuves/remise-19-novembre.md) consigne les vérifications ; les rapports plus anciens gardent leur date et leur version de référence.

## État actuel

- Disponible : partie complète, choix et modification des quatre couleurs, dix essais, historique, indices avec doublons, victoire, défaite et nouvelle partie.
- Vérifié : 22 tests historiques, 3 scénarios S5, 31 tests API 0.2 et 17 contrôles du navigateur, réussis localement puis sur le site publié ; résultats et limites dans le [bilan API](docs/preuves/api02-bilan-25-novembre.md).
- Publication : jeu et API 0.2 sur GitHub Pages. L’installation PWA est ajoutée après la correction mobile 06d8237 ; voir les vérifications et leur version dans le [bilan PWA](docs/preuves/pwa-27-novembre.md).
- Limites : la partie est perdue au rechargement ; le parcours complet au clavier reste à vérifier. La correction mobile a été contrôlée dans deux formats de l’aperçu et sur Sony XQ-AS52 sous Android avec Chrome, selon le retour de l’étudiante le 27 novembre.
- Questions ouvertes : les couleurs sont-elles faciles à identifier sans distinguer leurs teintes ? Le jeu est-il confortable au clavier ?

## Règles et source

Référence : [énoncé officiel, édition 2.2, annexe code-couleurs-1.0](https://docs.google.com/document/d/17RUqUnEvIilitiNSY1kbK0QT7vBVcUeAT3L6ONJN8XU/edit). Le programme cache quatre couleurs parmi rouge, bleu, vert, jaune, orange et violet, avec répétitions possibles. La personne dispose de dix essais. Une proposition invalide ne consomme aucun essai. Les indices comptent d’abord les couleurs bien placées, puis les couleurs mal placées parmi les occurrences restantes, sans compter deux fois une occurrence. Quatre bien placées donnent la victoire, même au dixième essai ; sinon le dixième essai termine la partie. Une nouvelle partie efface l’historique et tire un code.

Les [sept règles complètes](docs/sources/regles.md) et le [périmètre du jalon 1](docs/sources/consigne-j1.md) sont conservés dans le projet.

## Commencer

Ouvrez [le jeu publié](https://amelieheg.github.io/code_secret_1/) dans un navigateur récent. Pour jouer localement, ouvrez `index.html`. Aucune installation ni aucun serveur ne sont nécessaires. La page doit afficher le plateau de dix essais, quatre emplacements vides et les six couleurs de la palette. Les polices en ligne sont facultatives : des polices locales prennent le relais sans connexion.

## Installer le jeu et utiliser le QR code

Une **PWA** est un site que le navigateur peut installer comme une application, avec un nom et une icône sur l’appareil. Ici, le nom est **Code secret** et l’icône représente quatre pions colorés.

![QR code vers le jeu publié](assets/qr-code-secret.png)

Scannez ce QR avec votre téléphone : il ouvre [l’adresse normale du jeu](https://amelieheg.github.io/code_secret_1/), sans mode de test. Dans le jeu, dépliez **« Installer Code secret sur mon appareil »**, sous le plateau, pour lire les étapes. Un bouton « Installer Code secret » apparaît si le navigateur le propose.

- **Sony Android avec Chrome :** menu ⋮, puis « Installer l’application » ou « Ajouter à l’écran d’accueil », selon la commande proposée.
- **Ordinateur avec Chrome ou Edge :** icône d’installation de la barre d’adresse ou commande d’installation du menu.
- **iPhone avec Safari :** menu de partage, puis ajout à l’écran d’accueil.

Confirmez le nom et l’icône, puis ouvrez le jeu depuis cette icône et jouez un coup. Les commandes d’installation dépendent du navigateur ; le QR ouvre le jeu, il ne l’installe pas automatiquement.

Après un premier chargement en ligne réussi, les fichiers du jeu sont disponibles hors connexion. **La partie n’est pas sauvegardée** : rouvrir ou recharger commence une nouvelle partie. L’installation est facultative ; le lien du jeu continue à fonctionner.

Les nouveaux fichiers sont expliqués dans le [bilan PWA et les preuves](docs/preuves/pwa-27-novembre.md). La PWA est publiée au commit 03dc97a. Les 56 tests réussissent ; les neuf contrôles PWA et les 17 contrôles navigateur de l’API réussissent localement puis sur le site publié. Le 27 novembre, l’étudiante confirme sur son Sony XQ-AS52, sous Android avec Chrome : QR ouvrant le bon jeu, installation réussie, nom et icône corrects, puis ouverture depuis l’icône et coup joué. Les versions d’Android et de Chrome ne sont pas relevées. L’installation sur ordinateur et le mode hors connexion sur le téléphone restent à vérifier ; le mode hors connexion a été contrôlé dans le navigateur automatisé.

## Jouer

1. Sélectionnez l’un des quatre emplacements, puis une couleur dans la palette. Le prochain emplacement vide est sélectionné automatiquement.
2. Pour corriger une couleur avant validation, sélectionnez à nouveau son emplacement.
3. Cliquez sur « Valider la proposition ». Une proposition incomplète est refusée sans consommer d’essai.
4. Consultez les deux nombres à droite de chaque proposition : pastille pleine pour les couleurs bien placées, cercle vide pour les couleurs mal placées.
5. Trouvez le code en dix essais. Le bouton « Nouvelle partie » remet le jeu à zéro avec un nouveau tirage aléatoire, qui peut par hasard être identique au précédent.

## Décision prise avec Codex

Le choix retenu avec Codex est de séparer le calcul des règles (`game.js`) de l’interface (`app.js`). Cela permet de vérifier les doublons et la fin de partie avec des codes connus sans dépendre d’un tirage aléatoire à l’écran. La contrepartie est de devoir aussi tester l’interface : un moteur correct ne prouve pas que les boutons et l’affichage fonctionnent.

## À quoi sert Node.js dans ce projet

**JavaScript** est le langage de programmation utilisé pour les règles et les interactions du jeu. Quand on ouvre le jeu, le navigateur exécute ce langage pour faire fonctionner les boutons, calculer les indices et afficher le résultat.

**Node.js** est un logiciel qui permet aussi d’exécuter du JavaScript directement sur un ordinateur, sans ouvrir la page du jeu. Dans ce projet, il sert à lancer les **tests automatiques** : le programme essaie des propositions connues et compare les réponses du jeu aux réponses attendues.

Par exemple, la commande `node game.test.js` signifie : « utiliser Node.js pour exécuter le fichier de tests game.test.js ». Une commande est une instruction écrite dans un terminal, une fenêtre qui permet de demander une action à l’ordinateur. Pour ce projet, ces commandes se lancent depuis le dossier principal, celui qui contient README.md et package.json.

| Pour faire quoi | Ce qui est nécessaire |
| --- | --- |
| Jouer ou faire essayer le jeu | Un navigateur et le lien du jeu. Aucune installation de Node.js nécessaire. |
| Relancer les tests sur son ordinateur | Node.js, puis les commandes indiquées ci-dessous. |
| Vérifier le code automatiquement sur GitHub | Le fichier de configuration de GitHub prépare Node.js et lance les tests sur les ordinateurs de GitHub. |

**npm** est un outil généralement fourni avec Node.js. Ici, il sert à lancer les raccourcis définis dans le fichier package.json :

- `npm test` lance les 22 tests historiques, les 3 scénarios de l’atelier 5 et les 31 tests API.
- `npm run check` vérifie que les fichiers JavaScript ne contiennent pas d’erreur de syntaxe, c’est-à-dire d’erreur dans la façon d’écrire le code. Ce contrôle seul ne prouve pas que les règles sont correctes.

Quand un rapport indique « Node.js 24.22.3 », ce nombre désigne la version du logiciel utilisé pour les tests. Le préciser aide une autre personne à reproduire les vérifications.

**Pour utiliser le jeu et remettre le fichier Word de J1, aucune installation de Node.js n’est nécessaire.**

## API commune de test 0.2

L’API est un ensemble de fonctions JavaScript pour vérifier le jeu depuis le navigateur. Elle utilise **la même partie et le même moteur que les boutons du plateau**.

Ouvrir [le jeu avec test=1](https://amelieheg.github.io/code_secret_1/?test=1) expose `window.codeSecretTest`, version `"0.2"`. Sans ce paramètre, cet objet est absent. En mode test, l’état initial est `not-started` ; en mode normal, une partie commence automatiquement.

- `getConfig()` lit les règles et la palette.
- `getState()` lit l’état sans le modifier et sans retourner le secret.
- `await startGame({ secret: [...] })` démarre avec quatre couleurs imposées ; sans option, le code est aléatoire.
- `await submitGuess([...])` envoie une proposition et attend que l’écran soit à jour.

Exemple à exécuter dans la console du navigateur en mode test :

```js
const api = window.codeSecretTest;
await api.startGame({ secret: ["rouge", "rouge", "bleu", "vert"] });
const state = await api.submitGuess(["rouge", "bleu", "rouge", "vert"]);
// state.lastResult : { wellPlaced: 2, misplaced: 2 }
// state.attempts : 1 ; même proposition et mêmes indices sur le plateau.
```

Un refus de proposition est décrit par `lastError`, sans essai consommé. Un démarrage invalide rejette une erreur et conserve toute la partie. Les tableaux et les états retournés sont des copies.

La [documentation API et les changements expliqués](docs/API-0.2.md) présentent les écarts initiaux, le fonctionnement commun et les vérifications, à partir du [contrat 0.2 fourni](https://docs.google.com/document/d/1hxqc3QfG0PTknulNIisBvg-0h0W7CjRe6eHC1q_jBYU/edit).

## Vérifier les règles

Depuis la racine du projet, avec **Node.js 18 ou plus récent** : `node game.test.js`. Le Node.js 6 fourni par certains anciens logiciels est insuffisant. Avec npm disponible : `npm run check` puis `npm test`. Aucune dépendance à installer.

Les tests couvrent les répétitions, les propositions invalides, la victoire au dixième essai, la défaite après dix propositions, le blocage des parties terminées et la réinitialisation.

| Cas | Résultat attendu | Résultat obtenu le 12 novembre 2026 |
| --- | --- | --- |
| Proposition incomplète | Refus, compteur et historique inchangés | Réussi dans les tests du moteur |
| Secret rouge–rouge–bleu–vert, proposition rouge–bleu–rouge–rouge | 1 bien placée, 2 mal placées | Réussi dans les tests du moteur |
| Code exact au dixième essai | Victoire, zéro essai restant | Réussi dans les tests du moteur |
| Dix propositions fausses, puis une proposition supplémentaire | Défaite puis refus sans mutation | Réussi dans les tests du moteur |
| Nouvelle partie après une fin | Historique vide, dix essais, code caché | Réussi dans les tests du moteur |

Les résultats détaillés et l’environnement figurent dans la [preuve d’exécution](docs/preuves/tests-regles.md), régénérable par `node game.test.js --rapport`. Ce rapport historique décrit le moteur initial du commit `3e2f7e0`. Les mêmes cas ont été rejoués après intégration de l’API le 25 novembre, avec le contrôle des nouveaux codes de refus : voir le [bilan API](docs/preuves/api02-bilan-25-novembre.md).

Résultat de l’exécution locale : **22 tests réussis, aucun échec**, avec Node.js 24.22.1 ; les trois fichiers JavaScript passent également le contrôle `node --check`. Le test du calcul des indices compare les 1 679 616 paires possibles de codes à un calcul de référence indépendant.

Dans Edge 157, les essais automatisés de l’interface confirment le refus d’une proposition de trois couleurs sans essai consommé, une victoire avec quatre couleurs exactes et le redémarrage. La légende est visible à 390 px et à 1280 px. Voir les [résultats du navigateur et les captures](docs/preuves/tests-navigateur.md). Le petit écran est simulé, pas un smartphone réel.

Publication du nouveau dépôt vérifiée le 12 novembre 2026 : [tests GitHub réussis](https://github.com/amelieheg/code_secret_1/actions/runs/43192639902) et [déploiement Pages réussi](https://github.com/amelieheg/code_secret_1/actions/runs/43192637128). Les quatre fichiers du jeu répondent en HTTP 200 et sont identiques aux sources locales après normalisation des retours de ligne : [preuve de publication](docs/preuves/publication.md).

## Vérifications préparées pour l’atelier du 18 novembre

Le [support S5 et ses notes](https://docs.google.com/presentation/d/1sO-jTstfaDlU-4PSp3cSrMlqkXfi76oaD-TIbbVDz78/edit) demandent d’écrire l’état de départ, l’action et l’attendu avant l’essai, puis de relever l’obtenu et la version. Les trois attendus ci-dessous sont consignés avant leur première exécution du 18 novembre.

Chaque cas part d’une nouvelle partie avec zéro essai et un historique vide. Le secret connu est imposé uniquement dans le programme de test, grâce à la fonction de tirage contrôlable du moteur existant. Aucun mode de triche n’est ajouté au jeu publié.

| Type | Secret de départ | Action | Attendu avant essai | Obtenu |
| --- | --- | --- | --- | --- |
| Normal | rouge, bleu, vert, jaune | proposer rouge, bleu, orange, violet | 2 bien placées, 0 mal placée ; 1 essai et 1 entrée d’historique | Conforme : 2 / 0, 1 essai, 1 entrée |
| Limite du cours | rouge, rouge, bleu, vert | proposer quatre rouges | 2 bien placées, 0 mal placée ; 1 essai et 1 entrée d’historique | Conforme : 2 / 0, 1 essai, 1 entrée |
| Négatif | rouge, rouge, bleu, vert | proposer rouge, bleu, vert | refus expliqué ; zéro essai, état et historique inchangés | Conforme : refus expliqué, zéro essai, état inchangé |

Commande exécutée : `node tests/atelier5.test.cjs --rapport`. Résultat du 18 novembre : **3 scénarios réussis sur 3**, avec Node.js 24.22.3 sous Windows. Voir la [sortie détaillée avec attendu et obtenu](docs/preuves/atelier5-18-novembre.md). Le commit du dossier au lancement était 9a44362 ; la comparaison réelle confirme que le moteur est identique à celui du commit de référence 29c1ad3 utilisé ce jour-là. Le tag de remise est ensuite actualisé le 19 novembre avec le README révisé, sans changer ce moteur.

Le site publié a aussi été ouvert et utilisé le 18 novembre : proposition incomplète refusée sans essai, proposition complète enregistrée et redémarrage vérifié. Voir le [résultat des clics dans le navigateur](docs/preuves/site-18-novembre.md). Ce contrôle ne connaît pas le secret tiré par le site.

Test croisé avec un binôme : **non réalisé**, confirmé le 18 novembre. Il ne faut pas le confondre avec les essais automatiques. Les [critères d’évaluation](https://docs.google.com/document/d/12frV3vQ_56p4iZkzQG4BskaaSHbMgCwzQUwbAcS2S5A/edit) prévoient le retour après essai du jeu d’un camarade pour J2.

## Essai du jeu d’une camarade

Lors d’une partie jouée avec Codex depuis le [plateau du jeu](https://leelee-heg.github.io/code-secret/), j’ai fait valider trois couleurs en laissant le quatrième emplacement vide. Le jeu a conservé les dix essais, mais le message « Couleur non autorisée » pouvait faire croire qu’une couleur déjà choisie était incorrecte. Je suggère d’afficher « Choisissez une couleur pour le 4ᵉ emplacement » et de mettre en évidence la case vide.

### Bilan de l’atelier

Les deux jeux ont donné les mêmes résultats sur la suite commune. Les **23 contrôles de l’API 0.2** et les **1 296 codes secrets** ont tous réussi, sans écart ni interruption. Cela confirme, dans les cas testés, le calcul des indices avec répétitions, le refus des propositions invalides sans perte d’essai, la victoire et la défaite au dixième essai, ainsi que la remise à zéro.

[Rapport de mon jeu](docs/preuves/atelier7-rapport-mon-jeu.md) · [Rapport du jeu de ma camarade](docs/preuves/atelier7-rapport-jeu-camarade.md)

**Ce qu’il reste à vérifier.** Chaque code secret a été testé avec une proposition de référence et, si nécessaire, la proposition exacte. Les autres paires secret–proposition restent à explorer. L’essai sur le plateau de ma camarade a aussi montré un point que les résultats de l’API ne révèlent pas. Quand la quatrième case était vide, les dix essais ont bien été conservés, mais le message « Couleur non autorisée » ne disait pas quelle case compléter. Un message qui indique la case vide rendrait la correction plus claire.

## Essai sur petit écran du 27 novembre

Scénario écrit avant l’essai : composer rouge, bleu, vert, jaune, valider puis retrouver la proposition et ses deux indices dans l’historique. Les nombres précis ne sont pas fixés à l’avance car le secret est aléatoire.

Versions testées : 829ba6d avant correction, puis 06d8237 après publication. Dans l’aperçu du navigateur intégré de Codex sous Windows, les formats 390 × 844 et 360 × 800 ont été comparés après plusieurs coups.

| Essai | Attendu | Obtenu |
| --- | --- | --- |
| Aperçu 390 × 844 | Boutons et indices lisibles ; historique consultable par défilement | Trois coups validés et conservés, sans débordement horizontal |
| Même partie, 360 × 800 | Historique conservé ; même indice pour une proposition répétée ; plateau dans l’écran | Quatrième coup enregistré avec les mêmes indices que le premier (1 bien placée, 2 mal placées). Défaut de largeur observé : 369 px pour 345 px utiles |
| Correction CSS locale, deux formats | Supprimer le débordement et conserver les interactions et l’historique | Vérifié dans Edge : 345 / 345 px à 360 px et 375 / 375 px à 390 px ; quatre coups et défilement conservés. Publication confirmée, puis mêmes largeurs vérifiées dans l’aperçu du site publié |
| Site corrigé 06d8237 dans l’aperçu | Même scénario, historique conservé et aucun débordement | Quatre coups conservés ; indice répété 0 bien placée / 2 mal placées ; 345 / 345 px à 360 px et 375 / 375 px à 390 px ; défilement et lisibilité vérifiés |
| Smartphone réel Sony XQ-AS52 sous Android, Google Chrome | Sélection et validation tactiles possibles ; indices et historique lisibles | L’étudiante confirme le 27 novembre, après rechargement du site corrigé et nouvel essai : tout reste utilisable et lisible. Versions d’Android et de Chrome non relevées |

Le test réel sur téléphone est un retour déclaré par l’étudiante. La version de référence du site a été vérifiée depuis l’ordinateur ; le cache du téléphone n’a pas été contrôlé séparément. Les indices peuvent différer entre deux parties si le secret change.

Le [compte rendu détaillé et la correction](docs/preuves/mobile-27-novembre.md) présentent les étapes, les mesures et les preuves avant/après. Le nouveau test sur téléphone après publication est confirmé par l’étudiante. Le tag jalon-1 reste inchangé.

## Correction expliquée

À une largeur de 760 px ou moins, la règle CSS `.guide,.little-note{display:none}` masquait aussi la légende des indices. L’attendu est de conserver les explications « Bien placée » et « Mal placée » sur petit écran. Le commit `a4438ce` retire `.guide` de cette règle. Voir la [preuve de code avant/après](docs/preuves/correction-mobile.txt), la [copie du CSS avant correction](docs/preuves/style-avant.css.txt) et les [captures de reproduction avant/après](docs/preuves/tests-navigateur.md). Le même essai à 390 px reproduit la légende masquée avec l’ancien CSS, puis visible avec le CSS corrigé, sans débordement horizontal. L’image « avant » est une reconstitution avec le CSS sauvegardé ; aucun essai sur téléphone réel n’est annoncé.

## Fichiers

- `index.html` : interface française.
- `style.css` : présentation et adaptation aux petits écrans.
- `game.js` : moteur partagé et calcul des indices.
- `api.js` : façade publique du contrat 0.2, reliée à la partie de l’interface.
- `app.js` : interactions et affichage.
- `game.test.js` : tests historiques des règles.
- `tests/api02.test.cjs` et `tests/api02.browser.cjs` : contrat et intégration avec le plateau.
- `manifest.webmanifest` : nom, icônes et adresse de démarrage de l’application installée.
- `pwa.js` et `sw.js` : installation et fichiers disponibles hors connexion, indépendamment des règles.
- `assets/` : icônes et QR code ; `tools/generate-pwa-assets.py` permet de les recréer.
- `tests/pwa.browser.cjs` : vérification PWA, rechargement hors connexion et compatibilité API.
- `AGENTS.md` : consignes durables pour travailler avec Codex.
- `.github/workflows/` : tests et publication Pages vérifiés sur le nouveau dépôt.

Documentation préparée à partir du [support S4 du 11 novembre](https://docs.google.com/presentation/d/1Yi_XaAN5B_8kT8FrJXQ6rpPXLBk-8riz5rpyb55_Weo/edit), du [guide README](https://docs.google.com/document/d/10FoB8lHkMB_Ys30Zcll1dFR_1TZ5nlNyhXRihrIIFjw/edit) et du [guide AGENTS](https://docs.google.com/document/d/1_epbOr-PrHMvFYcZaeLMDIjAmcKWd40ORtTX8Ia6_Sw/edit).
