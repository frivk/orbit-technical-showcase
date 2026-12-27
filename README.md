# ORBIT — presentation technique

ORBIT est un projet d'intelligence artificielle auto-hébergée que je développe dans le cadre de SKYPHI AI. Cette vitrine présente une partie de ma démarche expérimentale à un jury d'école d'ingénieurs, sans exposer le projet complet.

## Démarche technique

J'explore l'adaptation et l'inférence locale d'un modèle de langage avec des ressources matérielles limitées. Un premier cycle documenté vise une adaptation par QLoRA. Le script décrit Ministral 3 8B comme modèle visé ; le checkpoint réellement chargé reste à confirmer. Les artefacts examines comprennent des étapes de fusion et de quantification et des fichiers GGUF.

## Observations et évaluation

Le journal du premier cycle indique 142 exemples sur 177, deux époques et environ 43 minutes sur une RTX 3060 Laptop GPU. Les premières et dernières pertes affichées sont 0,444 et 0,178. Il annonce 71 pas au depart et 72 à la fin : cet écart reste à éclaircir. La baisse de perte ne démontre pas à elle seule un gain sur des données indépendantes.

Un manifeste distinct décrit un jeu de reserve de 72 éléments : 64 en anglaise, 4 en français et 4 en arabe. Il ne constitue pas un résultat de modèle. Je ne présente pas de score ici : chaque résultat doit être relié au modèle, aux données et au protocole avant interpretation.

## Périmètre et limites

Cette presentation repose sur une copie de travail ; la version de reference et la reproductibilité des évaluations restent à confirmer. Ce dépôt est une vitrine documentaire : il ne contient ni code opérationnel, ni jeux de données, ni poids de modèle, et ne permet pas de reproduire l'expérience.

## À propos

Je suis Adam Boutjanoute, étudiant en CPGE ATS genie mécanique, major de promotion du BTS CIEL et fondateur de SKYPHI AI. Mes centres d'intérêt techniques sont l'intelligence artificielle, l'électronique, la programmation, les systems embarqués et la mécatronique. Ce projet independent accompagne mes études et ma démarche d'apprentissage et d'expérimentation.