# Réflexion sur le devoir MavenSensorHub

## Choix de design de packages

Le projet suit une architecture modulaire claire avec séparation des responsabilités :
- **utils** : Module utilitaire indépendant (aucune dépendance interne)
- **sensor-data-collection** : Expose les types de données (SensorData, SensorType) et interfaces (ISensor, ISensorFactory)
- **data-management** : Gère les données via l'interface IDataManager, dépend seulement de sensor-data-collection et utils
- **report-generation** : Génère des rapports sans dépendre directement de data-management
- **user-interface** : Interface utilisateur qui orchestre l'affichage
- **main-application** : Point d'entrée qui assemble tous les modules

## Changements dans le parent POM et pourquoi

Centralisation de la configuration dans le POM parent pour éviter les redondances :
- **dependencyManagement** : JUnit 5.10.0 versionnée une seule fois
- **pluginManagement** : Tous les plugins centralisés avec versions figées (compiler 3.11.0, enforcer 3.4.1)
- **maven-compiler-plugin** : Migration vers `<release>21</release>` pour simplification et modernité
- **maven-enforcer-plugin** : Ajout pour imposer Java 21 minimum et vérifier la convergence des dépendances
- Suppression des propriétés Java redondantes dans tous les modules enfants (héritage du parent)

## Risques évités

- **Dérive de versions** : Sans dependencyManagement, chaque module pourrait utiliser des versions différentes de JUnit ou autres dépendances
- **Incohérence Java** : Les modules utilisaient Java 17 alors que le parent indiquait Java 21 (problème détecté et corrigé)
- **Maintenance difficile** : Sans pluginManagement, mettre à jour un plugin nécessiterait de modifier tous les POMs enfants
- **Dépendances cycliques** : Les package-info.java documentent les frontières pour éviter les couplages interdits

## Prochaine amélioration

Créer un module **api** ou **spi** (Service Provider Interface) pour formaliser les contrats entre modules. Par exemple, introduire `com.jad.report.spi.ReportDataProvider` dans report-generation, implémentée par data-management, suivant le principe DIP (Dependency Inversion Principle). Cela réduirait encore le couplage entre report-generation et data-management.

