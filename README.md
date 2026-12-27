# ORBIT — presentation technique

ORBIT est un projet d'intelligence artificielle auto-hébergée que je développe dans le cadre de SKYPHI AI. Cette vitrine présente au jury une partie de ma démarche expérimentale autour des modèles de langage, sans exposer le projet complet.

> **Périmètre :** ce dépôt est documentaire. Il ne contient ni code opérationnel, ni jeux de données, ni poids de modèle et ne permet pas de reproduire l'expérience.

## Démarche technique

J'explore l'adaptation et l'inférence locale d'un modèle de langage avec des ressources limitées. Le premier cycle documenté vise une adaptation par QLoRA. Le script décrit Ministral 3 8B, partie texte, comme modèle visé ; le checkpoint effectivement chargé reste à confirmer. Les artefacts examines comprennent des étapes de fusion et de quantification ainsi que des fichiers GGUF.

## Observations d'entraînement

Les journaux examines décrivent deux cycles distincts dans une copie de travail :

- **r1 :** 142 exemples sur 177, deux époques et environ 43 minutes sur RTX 3060 Laptop GPU. Les premières et dernières pertes affichées sont 0,444 et 0,178. Le journal annonce 71 pas au depart et 72 à la fin ; cet écart reste à éclaircir.
- **r2 :** 592 exemples sur 638, deux époques et environ 1 h 47 min ; 296 pas d'optimisation indiqués en fin de cycle.

Ces valeurs décrivent l'entraînement. Une baisse de perte ne démontre pas à elle seule un gain sur des données indépendantes.

## Évaluation et résultats

Un manifeste distinct décrit un jeu de reserve de 72 éléments : 64 en anglaise, 4 en français et 4 en arabe. Il ne constitue pas, à lui seul, un résultat de modèle.

Un résumé séparé rapporte, pour `skyphi-v2.9-targeted:latest`, 90 cas dans chacun des groups « modèle seul » et « avec outil ». Dans chaque groupe, les champs `strict` et `numeric` indiquent 63/90 (70 %) et la latence Moyenne indiquée est de 3,278 s.

Le detail du protocole, la signification precise des champs et le lien éventuel avec M8 restent à confirmer. Ces chiffres ne sont pas un score M8 ; leur reproductibilité doit être vérifiée avant toute comparaison.

## À propos

Je suis Adam Boutjanouite, étudiant en CPGE ATS genie mécanique, major de promotion du BTS CIEL et fondateur de SKYPHI AI. Mes centres d'intérêt techniques sont l'intelligence artificielle, l'électronique, la programmation, les systems embarqués et la mécatronique. Ce projet independent accompagne mes études et ma démarche d'apprentissage et d'expérimentation.

Site : [SKYPHI AI](https://skyphi.netlify.app/)
