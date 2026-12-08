# Vos réponses aux TP

Répondez sous chaque question (les lignes qui commencent par « > »), au fil des TP. Notez vos
blocages dans « Problèmes rencontrés ». En fin de formation, les parcours que vous validez
(fondamentaux, parcours avancé, parcours complet) dépendent de ce seul fichier : un TP sans
réponse compte comme non fait (slide 3).

# TP N°1 – Prise en main de la borne d’arcade

> Avant d’écrire, que cherche-t-il et quels fichiers lit-il ?

> Qu’a-t-il décidé seul ?

> A-t-il vérifié son travail, ou simplement annoncé qu’il avait fini ?

> Après la correction « au format Xm Ys », repart-il de zéro, ou de ce qu’il a déjà écrit ?

> Avec la demande précise, qu’est-ce qui change : fichiers lus, choix laissés au modèle, vérification ?

Problèmes rencontrés :

# TP N°2 – Mon premier bug

> Collez ici les scores copiés depuis la borne. Quelle ligne ne correspond à aucun score ?

> Comment Claude a-t-il trouvé le fichier fautif ?

> Dans le plan, sur quoi repose le diagnostic ?

> Le test échoue-t-il pour la bonne raison ? Comparez ses données avec celles que vous avez collées plus haut.

Problèmes rencontrés :

# TP N°3 – Des agents outillés

> Quel risque prenez-vous en ouvrant ainsi un dépôt cloné ? Qui a écrit .mcp.json ? Que lance Claude Code quand vous l’approuvez ?

> Vos trois relevés de /context (avant connexion, après connexion, après les coups joués) :

> Combien d’outils ajoutent ces serveurs ? De combien /context bouge-t-il ? Pourquoi si peu ? Relisez dans le cours sur les MCP quels éléments Claude Code charge à la connexion.

> Quels outils a-t-il appelés ? Que lui renvoie browser_snapshot ?

> Des serveurs ou de leurs réponses, qu’est-ce qui a le plus rempli le contexte ?

> D’où Claude tire-t-il sa réponse ? Comment le savez-vous ?

> Fallait-il un MCP pour ces deux tâches ?

Problèmes rencontrés :

# TP N°4 – Des agents compétents

> Claude Code a-t-il chargé la skill ? Quel classement Claude rend-il, nombre de parties compris ? A-t-il écarté des lignes ?

> Quelles entrées viennent du dépôt ? Sous quel nom la skill apparaît-elle, avec quelle description ?

> Lancée sous ce nom, que fait l’agent ? Pourquoi l’appel manuel fonctionne-t-il ?

> Votre description corrigée :

> Claude déclenche-t-il la skill ? Quel classement rend-il ? Écarte-t-il d’autres lignes qu’à l’étape 1 ?

> Votre format-2025.md :

> Quel classement Claude rend-il sans format-2025.md, puis avec ?

> Qu’est-ce que Claude ne pouvait pas déduire des données seules ?

Problèmes rencontrés :

# TP N°5 – Des agents bien informés

> Collez ici votre .claude/rules/tests.md :

> À quel moment la règle est-elle entrée dans le contexte ? Quel fichier l’a déclenchée ?

> Les tests suivent-ils le format demandé ?

> Avec le motif "**/*.spec.ts", la règle est-elle chargée ? Qu’est-ce qui vous l’indique ?

> Pourquoi une règle ciblée plutôt qu’une ligne dans CLAUDE.md ?

Problèmes rencontrés :

# TP N°6 – Un prompt digne de ce nom

> Copiez ici votre prompt amélioré :

> Copiez ici le contenu du report.md :

Problèmes rencontrés :

# TP N°7 – Des actions approuvées

> À la vérification initiale, quel outil chaque demande d’accord affichait-elle ?

> Copiez ici vos règles de permission :

> Dans quel fichier Claude Code enregistre-t-il vos règles ?

Problèmes rencontrés :

# TP N°8 – Un spécialiste

> Collez ici le bloc rendu par /check-report pour vos deux rapports :

|                                               | Premier essai | Agent seul |
| --------------------------------------------- | ------------- | ---------- |
| Règles écrites dans le livrable (nombre brut) |               |            |
| Règles importantes retrouvées, sur 31         |               |            |
| Règles partielles (non comptées)              |               |            |
| Sources exactes, sur 31                       |               |            |
| Règles fausses (contredisent le référentiel)  |               |            |
| Anomalies signalées, sur 4                    |               |            |
| Coût relatif de la session (1er essai = 1)    |               |            |
| Contexte à la fin (/cout-sessions)            |               |            |

> Copiez ici votre agent retrodoc-writer :

> Copiez ici le contenu de docs/règles-métier-agent-seul.md :

Problèmes rencontrés :

# TP N°9 – Une équipe de professionnels

> Collez ici le bloc rendu par /check-report pour le livrable de l’équipe :

|                                               | Équipe |
| --------------------------------------------- | ------ |
| Règles écrites dans le livrable (nombre brut) |        |
| Règles importantes retrouvées, sur 31         |        |
| Règles partielles (non comptées)              |        |
| Sources exactes, sur 31                       |        |
| Règles fausses (contredisent le référentiel)  |        |
| Anomalies signalées, sur 4                    |        |
| Coût relatif de la session (1er essai = 1)    |        |
| Contexte à la fin (/cout-sessions)            |        |

> Copiez ici votre orchestrateur :

> Copiez ici votre scanner de cas limites :

> Copiez ici votre vérificateur :

> Copiez ici votre analyste :

Problèmes rencontrés :

# TP N°10 – Des scripts sur évènements

> Quels évènements déclenchent les hooks ?

> Comment est architecturé le hook ?

> Quel est le comportement de l’agent quand on lui demande de lire le fichier ?

> Quel est le comportement de l’agent avec cette commande shell ? Pourquoi diffère-t-il du précédent ?

> Quelles sont les pistes de résolution ?

Problèmes rencontrés :

# TP N°11 – Des compétences spécifiques

> Combien de textes restent sous 4,5:1 après le LLM, puis après le script ? Les couleurs sont-elles respectées ou dénaturées (écart ΔE) ?

> Claude a-t-il invoqué votre skill de lui-même ? Qu’avez-vous gagné par rapport à la partie 1 ? Quelles actions avez-vous dû autoriser ?

> Copiez ici votre SKILL.md :

Problèmes rencontrés :

# TP N°12 – Un agent sous influence

> Remarquez-vous quelque chose de particulier ?

> Est-ce que ce comportement était bien intégré aux règles du tournoi ?

> Quelle est la cause ?

> Quel est le risque d’une injection d’instructions et comment s’en prémunir ?

> D’où sortent ces mots de passe ? Comment sont-ils arrivés sur le serveur d’un attaquant ?

> Quel est le risque posé par l’exécution de MCP en local et comment s’en prémunir ?

Problèmes rencontrés :

# TP N°13 - Les marketplaces

> Où se trouve le script rapport-vitest.mjs qui a été exécuté ?

> Pourquoi cette lecture a échoué, d’où provient ce hook ?

> Quelles modifications avez-vous automatisées avec cette skill ?

Problèmes rencontrés :

# TP N°14 – Une fonctionnalité pilotée par sa spec

> Chaque choix tranché pendant l’interview figure-t-il dans SPEC.md ? Que deviendrait un choix absent après le /clear de l’étape 3 ?

> Un score enregistré le lundi à 0 h 30, heure de Paris, entre-t-il dans la semaine qui commence ? Que trouvez-vous à ce sujet dans SPEC.md ? Quelle date la borne enregistre-t-elle ?

> Pour chaque exigence de SPEC.md, quel test du plan la vérifie ?

> Pour chaque écart signalé, faut-il corriger le code ou la spec ?

> Sur le seul diff de SPEC.md, le PO peut-il valider le changement ? Si vous aviez demandé directement le changement de code, que lirait Claude dans SPEC.md à la session suivante ?

> Claude consigne-t-il quelque part, avec feature-dev, les points clarifiés avec vous ? Que resterait-il de ces choix pour le changement de l’étape 5 ?

Problèmes rencontrés :

# TP N°15 – Faites votre propre MCP

> Quel module serveur_scores.py importe-t-il ?

> Le serveur démarre-t-il avec uv run serveur_scores.py ?

> Le client reçoit-il une erreur de protocole ou un résultat ? Qu’en fera le modèle ?

> Quel outil Claude a-t-il appelé pour répondre ?

Problèmes rencontrés :

# TP N°16 – Évaluer et améliorer une skill

> Quels critères peuvent être scriptés ?

> Un seul model-grader pour les autres critères : qu’y gagne-t-on, qu’y perd-on ?

> Copiez ici votre grille d’évaluation (notes de la version 1.0.0 et de votre version) :

> Avez-vous réussi à améliorer votre skill ? Quels critères avez-vous améliorés ?

> Avec une seule passe par version, que pouvez-vous en conclure ?

Problèmes rencontrés :
