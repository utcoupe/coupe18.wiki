# feedback_webclient

Le webclient permet d'interagir facilement avec les éléments ROS depuis une simple page web, hébergée sur le robot. C'est une adaptation et amélioration du [ros-control-center](https://github.com/pantor/ros-control-center).

## Technologies
### Nœuds ROS

- [**rosbridge**](http://wiki.ros.org/rosbridge_suite) est un meta-packet fournissant des outils comme un **serveur WebSocket** qui permet de transporter des données de manière bidirectionnelle entre le système ROS et l'extérieur.
- [**tf2_web_republisher**](http://wiki.ros.org/tf2_web_republisher) permet de compléter rosbridge en ajoutant l'option d'interagir avec des **transforms** [tf2](http://wiki.ros.org/tf2).

### Client
- [**AngularJS**](https://angularjs.org/) fournit un système de **templates** HTML qui permet une grande modularité, ainsi que du **data-binding**, utile pour l'actualisation automatique des données affichées.
- [**Bootstrap**](http://getbootstrap.com/) et son adaptation à angular [UI Bootstrap](http://angular-ui.github.io/bootstrap/) permettent de développer rapidement une **interface** cohérente et responsive.
- [**roslibjs**](http://wiki.ros.org/roslibjs) permet de communiquer par **WebSockets** avec le serveur rosbridge. Il permet de publier sur des topics, les écouter, appeler des services et des [actions](http://wiki.ros.org/actionlib), ainsi que d'interagir avec les paramètres ou les transforms tf2.
- [**Chart.js**](http://www.chartjs.org/) et son adaptation à angular [angular_chart.js](https://jtblin.github.io/angular-chart.js/) sont utiles pour afficher les différentes **courbes d'asservissement** lors du réglage du PID.
- [**underscore.js**](http://underscorejs.org/) est un ensemble d'outils pratiques pour travailler sur des listes ou dictionnaires.
- [**three**](https://threejs.org/) est utilisé pour afficher un **simulateur** en 3 dimensions.
- [**raphael**](https://dmitrybaranovskiy.github.io/raphael/) permet de simplifier l'utilisation d'images vectorielle, notamment pour l'affichage des points de **lidar**.

## Onglets

### Diagnostic
### Asserv
### Télécommande
### Settings