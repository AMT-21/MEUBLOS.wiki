# Version de Java

Utilisation de Java 8 - J2EE car c'est une contrainte du module. Voir https://nicolas-glassey.gitbook.io/amt-backlog-1/#contraintes-du-module 

# Framework

- Java 8 - J2EE Spring car utilisant l'injection de dépendance permet de facilement ajouter des modules ou "briques". C'est un framework très connu et on aura peu de peine à trouver de la documentation en ligne. Utilisation de SpringBoot pour rapidement démarrer le projet. D'autres alternatives 

Alternatives considérées :
- J2EE : n'est pas open-source (propriété de Oracle). D'après les avis, on a déterminé que l'utilisation de Spring était prédominante aujourd'hui car moins complexe et lourd que JavaEE.
- Les autres technologies web comme PHP (framework Laravel), JavaScript (framework React / Vue) n'étaient pas utilisables car la contrainte était Java 8.

# Moteur de template

- Thymeleaf : est très bien intégré à Spring Boot. Il utilise la syntaxe HTML 5 standard. Les tests de Spring MVC sont également bien intégré, on peut ainsi effectuer des tests (assertions) sur le rendu d'un template facilement.

Alternative considérée :

- JSP : il nous semblait que JSP possédait une courbe d'apprentissage plus élevée et nous parlait moins de part ses tags / mots-clés spécialisés. Aussi, pour modifier la vue, l'on doit recompiler et déployer tout le projet avec JSP tandis qu'avec Thymeleaf, modifier la vue et recharger la page suffit.

# Environnement de déploiement

- OS : Debian 11. Installé par défaut sur l'instance Amazon. Compatible avec Tomcat et MySQL
- Serveur applicatif : Apache Tomcat 9.0.54. Serveur applicatif le plus répandu (solutions à des problèmes plus facilement trouvable grâce à la communauté) et bien documenté (selon nous). Nous n'avons pas choisi la version 10 car elle ne fonctionne pas avec les package SpringBoot (voir https://github.com/spring-projects/spring-boot/issues/22414). Il est par défaut intégré avec Spring Boot et est gratuit.
- Moteur de BDD : MySQL. Bien connu par les membres de l'équipe

Alternatives considérées :

- OS : pour notre stack et dans le cadre de ce projet, nous avons déterminé que toutes les distributions Linux se valaient.
- Serveur applicatif : Payara - c'est l'option avec laquelle nous étions parti au départ mais nous avons eu des soucis de mise en place et Tomcat est par défaut intégré avec Spring Boot ce qui facilitait l'utilisation
- Moteur de BDD : PostgreSQL - par rapport à MySQL, ajoute des fonctionnalités supplémentaires comme l'héritage de tables et la surcharge de fonction. Nous avons déterminé que c'était pas des fonctionnalités qui nous intéressaient pour le projet.

# Organisation

- Communication : MS Teams, Telegram
- Backlog : iceScrum (fourni par M. Glassey)