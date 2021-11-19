Ci-dessous retrouvez la documentation de développement

# Instructions pour activer le "hot reload"

Il peut être pratique pendant le développement de ne pas avoir à relancer l'application web lorsque l'on fait des changements. On peut activer le hot reload pour que le lancement s'effectue à chaque sauvegarde de code source. Les instructions pour activer cette fonctionnalités peuvent être retrouvées ici https://stackoverflow.com/a/45757497/5661244 


# Gestion de la BDD avec JDBC, Hibernate & Flyway

L'application fonctionne avec JDBC pour la création de la BDD, Hibernate pour valider le schéma et Flyway pour la gestion des migrations. Pour pouvoir faire tourner le tout sur votre environnement local, une fois votre serveur MySQL local installé et en route, il vous faudra configurer les accès à celle-ci dans le fichier `applications.properties` :
```
[...]
spring.datasource.username=root
spring.datasource.password=<your-pass>
[...]
```

L'instruction permettant à JDBC de créer la BDD se trouve sur la seconde ligne d'`applications.properties` : `spring.datasource.url=jdbc:mysql://localhost:3306/meublos?createDatabaseIfNotExist=true`

Ceci va avoir pour effet de créer la base de données, mais celle-ci sera vide (pas de tables).

C'est grâce à un script SQL (on appelle ça une migration) que Flyway va créer les tables et insérer des données. Les migrations se trouvent dans le dossier `ressources/db/migration`. Les migrations doivent toujours être nommées suivant le schéma suivant : `VX__name.sql`. Il y a pour le moment une première migration `V1__init.sql` qui s'occupe de créer les tables et d'insérer quelques données de tests.

Si le schéma de BDD venait à évoluer (ajout de colonnes, de tables, etc), on ne peut pas modifier la migration existante. Il faudra créer une nouvelle migration. Pour ceci il suffit simplement de créer un nouveau fichier SQL et de le nommer comme précédemment indiqué. Le but des migrations est d'ainsi avoir un historique de l'évolution du schéma de BDD.

Hibernate va s'occuper, à chaque lancement de l'application, de valider le schéma de BDD présent sur le serveur MySQL par rapport aux migrations présentent dans le dossier `ressources/db/migration` (il va simplement les comparer). Ceci s'effectue grâce à l'instruction `spring.jpa.hibernate.ddl-auto=validate` présente dans `applications.properties`.

# Interactions avec la BDD avec JPA (Java Persistence API) ORM

Nous avons créer des objets Java, utilisant des annotations de la JPA, pour représenter nos tables dans la BDD. Ce mapping nous permet de manipuler les données de la BDD comme si elles étaient de simples objets Java. On peut ensuite créer des classes `service`, étendant les capacités des `repositories` (voir https://docs.spring.io/spring-data/data-commons/docs/1.6.1.RELEASE/reference/html/repositories.html) pour utiliser des fonctions comme `findAll()` ou `findById()`, nous permettant de récupérer les données présentes dans la BDD


