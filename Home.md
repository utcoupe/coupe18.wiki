# General architecture
- Installation
- Main ROS message interactions *(dégueulasse oui, j'accepte tout don de schéma venant d'une âme charitable ^^')*
[[https://github.com/utcoupe/coupe18/blob/master/doc/software_architecture/simple_links.png|alt=simple_architecture_links]]
- Strategy launch procedure and game ending:
 [[https://github.com/utcoupe/coupe18/blob/master/doc/software_architecture/system_init_workflow.jpg|alt=system_init_workflow]]

# Technical documentation
### Arduinos
- [`asserv`](wiki/arduino_asserv) : a dedicated arduino in the robot manages the wheels' trajectory and movement; also connected to the odometry system. Connected to ROS with the `drivers_ard_asserv` wrapper node.
- [`others`](wiki/arduino_others) : manages all movement requests for servos, PWM devices and motors, and publishes all arduino-connected sensors (e.g. belt sensors, color sensor) directly to a ROS topic using rosserial.
- [`hmi`](wiki/arduino_hmi) : used to display a selection interface on a mini-oled screen with selection buttons for selecting the robot strategy and team before the game starts. Also displays the estimated AI score.

### ROS Nodes
- **feedback**
    - [`webclient`](wiki/feedback_webclient) : web server that provides an easy way to manually publish on topics or send service/action requests, diagnose topic data and visualize many of the important nodes' elements.
    - [`rviz`](wiki/feedback_rviz) : we regularly use RViz, a well-known ROS tool that lets us visualize and debug our system with a real-time or simulated 3D render of the map, robots and virtual elements (collisions zones, waypoints, trajectories...).
    - [`sensors_simulator`](wiki/feedback_sensors_simulator) : simulates sensor data when the system is executed in simulation mode. Can also provide fake laser scans for `processing/particle_filter`.
- **ai**
    - [`game_status`](wiki/ai_game_status) : nœud responsable de donner l'état global du système aux autres noeuds. Diffuse un démarrage ou arrêt global du système suite à des événements dans les noeuds.
    - [`scheduler`](wiki/ai_scheduler) : nœud qui décide des ordres à effectuer. Possède un arbre des actions possibles avec des liens de dépendance et prend des décisions dynamiquement en fonction des résultats donnés par les nœuds d'actions.
    - [`scripts`](wiki/ai_scripts) : nœud auxiliaire à `ai/scheduler`, permettant d'exécuter des enchainements d'actions qui ne seraient pas réalisables avec un simple arbre dans `scheduler`.
    - [`timer`](wiki/ai_timer) : nœud publiant le temps écoulé et restant du match. Publie un message d'avertissement à la fin du match pour enclencher un arrêt total.
- **memory**
    - [`map`](wiki/memory_map) : sert de base de données des états et positions de tous les objets présents sur la carte (balles cubes, position des murs et obstacles fixes...), ainsi que les états des contenaires de la carte et du robot (combien de balles dans le réservoir à balles du robot, combien de cubes empilés sur la tour n°3...)
    - [`definitions`](wiki/memory_definitions) : stockage de tous les fichiers de définition de tous les autres nœuds. Le nœud répond aux requêtes de demande de fichiers en donnant la version du fichier pour le bon robot (GR ou PR).
- **navigation**
    - [`navigator`](wiki/navigation_navigator) : nœud qui gère l'exécution d'une trajectoire du robot d'un point A à un point B, en l'adaptant dynamiquement si des collisions ou obstacles sont prévus pendant le mouvement. Commande `drivers/ard_asserv` pour exécuter la trajectoire.
    - [`pathfinder`](wiki/navigation_pathfinder) : grâce à une carte connue, donne une trajectoire possible d'un point A à B en prenant en compte les obstacles connus lorsque `navigation/navigator` le demande.
    - [`collisions`](wiki/navigation_collisions) : écoute les données de la ceinture, du lidar et d'autres capteurs pour déterminer s'il va y avoir collision entre le robot en mouvement et un obstacle. Notifie `navigation/navigator` quand il y a collision prévue.
- **movement**
    - [`actuators`](wiki/movement_actuators) : sert de dispatcher de requêtes d'actions de mouvement (commande de moteurs, servos,  glissières... autres que l'asservissement) vers le bon driver connecté au moteur en question à commander.
- **recognition**
    - [`localizer`](wiki/recognition_localizer) : écoute les données de tous les capteurs pour ensuite publier une estimation la plus précise possible de la position du robot.
    - [`enemy_tracker`](wiki/recognition_enemy_tracker) : écoute les données des capteurs pour identifier les positions des robots, en les trackant au cours du temps.
    - [`cp_recognizer`](wiki/recognition_cp_recognizer) : utilise la caméra RGB pour reconnaitre le plan de construction (spécifique 2018).
    - [`cube_finder`](wiki/recognition_cube_finder) : utilise les données filtrées de `lidar_objects` et données brutes pour trouver les positions des cubes (spécifique 2018).
- **processing**
    - [`lidar_objects`](wiki/processing_lidar_objects) : écoute les points bruts du lidar pour reconnaître et publier une listes de segments et cercles trackés au cours du temps.
    - [`belt_interpreter`](wiki/processing_lidar_objects) : écoute les données brutes de la ceinture et interprete si les distances trouvées visent un mur statique de la map ou un objet inconnu.
- **drivers**
    - [`lidar`](wiki/drivers_lidar) : se connecte au lidar et publie les points bruts.
    - [`imu`](wiki/drivers_imu) : se connecte à la centrale inertielle et publie les données brutes.
    - [`displacement`](wiki/drivers_displacement) : se connecte que capteurs de recalage et publie les distances.
    - [`camera`](wiki/drivers_camera) : publie au choix une photo sur demande ou un flux vidéo en continu venant d'une caméra RGB.
    - [`pico_flexx`](wiki/drivers_pico_flexx) : se connecte à la caméra ToF et publie le nuage de points 3D brut.
    - [`ax12`](wiki/drivers_ax12) : se connecte aux servos AX12 et éxecute les commandes de mouvement reçues depuis `movement/actuators`.
    - [`ard_asserv`](wiki/drivers_ard_asserv) : se connecte à l'arduino gérant l'asservissement et envoie les requêtes d'action de `navigation/navigator`. Retourne le statut de l'asserv et les données d'odométrie.
    - [`ard_others`](wiki/drivers_ard_others) : se connecte à l'arduino gérant les moteurs et servomoteurs et envoie les requêtes d'action de `movement/actuators`. Retourne les données des capteurs branchés à l'arduino (e.g. ceinture).
    - [`ard_hmi`](wiki/drivers_ard_hmi) : se connecte à l'arduino gérant l'écran de sélection de stratégie/couleur d'équipe et remonte les informations sélectionnées à `ai/scheduler`.
- **external nodes** (existing packages around the internet used in our system)
    - [`obstacle_detector`](wiki/ext_obstacle_detector) : listens to the lidar scands published by `urg_node` and simplifies the scan points to segments and circles. The circles are tracked in time and thus published with an instantaneous speed.