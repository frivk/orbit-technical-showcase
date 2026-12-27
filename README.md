ORBIT — IA auto-hébergée, un projet SKYPHI AI

Ce dépôt présente au jury une partie de ma démarche expérimentale autour des modèles de langage : adapter et exécuter un modèle en local, avec des ressources limitées (PC portable, GPU RTX 3060).

Périmètre : dépôt documentaire. Il ne contient ni code opérationnel, ni jeux de données, ni poids de modèle, et ne permet pas de reproduire les expériences.

SKYPHI AI

SKYPHI AI, que j'ai fondée, développe des logiciels d'autonomie, de perception géospatiale et d'intelligence artificielle de mission pour les systèmes sans pilote, aériens et terrestres. Deux exigences guident le projet : fonctionner avec des liaisons dégradées et garder la maîtrise des données grâce à l'auto-hébergement.

Axe 	Description
Orbit 	Plateforme d'IA conçue pour préparer des missions, vérifier des calculs d'ingénierie, écrire et contrôler des programmes de vol et analyser des images aériennes (français, anglais, arabe)
HUD Live 	Affichage tête haute : cap, vitesse, altitude, tangage, points de passage. La télémétrie de démonstration est séparée des données réelles
Géospatial 	Relief, pentes, visibilité, liaison radio (zone de Fresnel), coordonnées Lambert-93, UTM et MGRS, export GeoJSON
AMEZ 	Concept de drone à voilure fixe pour la cartographie, en développement. Seule une maquette non fonctionnelle (220 mm d'envergure) existe à ce jour

Principes de conception : l'opérateur conserve la décision, et les calculs sont vérifiés par des méthodes déterministes.

Démarche technique

Chaîne de travail : adaptation par QLoRA → fusion → quantification → fichiers GGUF.

Le modèle visé par le script d'entraînement est Ministral 3 8B (partie texte), noté « M8 ». Le checkpoint effectivement chargé reste à confirmer.

Entraînement

Cycle 	Exemples retenus 	Époques 	Durée 	Observations
r1 	142 / 177 	2 	≈ 43 min 	Perte affichée de 0,444 à 0,178
r2 	592 / 638 	2 	≈ 1 h 47 	296 pas d'optimisation

Une baisse de la perte décrit l'apprentissage ; elle ne démontre pas à elle seule un progrès sur des données nouvelles.

Évaluation

• Jeu de réserve : 72 éléments (64 en anglais, 4 en français, 4 en arabe). Aucun résultat sur ce jeu n'est présenté ici.
• Résultat préliminaire, version antérieure (skyphi-v2.9-targeted) : 63 / 90 (70 %), aussi bien avec le modèle seul qu'avec un outil ; latence moyenne d'environ 3,3 s.

Ce résultat n'est pas un score de M8. Le protocole et le sens exact des indicateurs doivent encore être documentés, et la reproductibilité vérifiée.

Difficultés rencontrées

• La consigne système utilisée à l'entraînement différait de celle utilisée à l'exécution.
• Une limite de longueur trop basse (1 024 tokens) tronquait ou écartait des réponses longues.

Pour le cycle suivant, les consignes ont été alignées et la limite portée à 1 792 tokens.

Prochaines étapes

1. Confirmer le checkpoint utilisé.
2. Documenter le protocole d'évaluation.
3. Comparer le modèle adapté au modèle de base sur des tâches jamais vues.
4. Rendre les résultats reproductibles.

À propos

Adam Boutjanouite, étudiant en CPGE ATS génie mécanique, major de promotion du BTS CIEL et fondateur de SKYPHI AI.

Centres d'intérêt : intelligence artificielle, électronique, programmation, systèmes embarqués et mécatronique.

Ce projet indépendant accompagne mes études et ma démarche d'apprentissage par l'expérimentation.

Site : skyphi.netlify.app