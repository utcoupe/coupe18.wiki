# Description
Le scheduler est le centre de l'Intelligence Artificielle du robot. Il est chargé de gérer l'enchaînement des actions à effectuer au cours du match, en adaptant la stratégie lorsque des problèmes sont rencontrés (route barrée par un ennemi, porte bloquée...). Les actions à réaliser sont décrites dans un simple XML, sous la forme d'un arbre de dépendances ; le scheduler les envoie progressivement aux noeuds de niveau inférieur en adaptant les requêtes suivantes en fonction des réponses reçues.


# Relations externes
## Dépendances
Aucune dépendance extérieure autres que les paquets référencés dans la partie communication.

## Communication
### Serveurs :
//TODO A définir : doit pouvoir être mis dans des états globaux de match : initialisation, calibration, armement, en jeu, fin de jeu.

### Client de :
- `/navigation/navigator/goto` : envoie des requêtes de mouvement de la base roulante lorsqu'une action nécessite un déplacement.
- `/movement/actuators/act` : envoie des requêtes de mise en position d'actionneurs pour exécuter des actions.
- `/memory/map/check` : le scheduler peut demander à la map si certaines conditions sont remplies avant d'exécuter une action (réservoir de balles pas encore plein, position du robot à un certain endroit...)

# Structure interne
Le noeud a un structure entièrement récursive : 