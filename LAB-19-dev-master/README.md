
# LAB 19 : Room, MVVM, Repository, ViewModel, LiveData et RecyclerView

Comprendre la différence entre :
une application codée “directement dans l’Activity”
une application structurée selon MVVM
Comprendre le rôle exact de chaque couche :
Entity : structure des données persistées
DAO : interface d’accès aux données
RoomDatabase : point central de la base SQLite
Repository : couche intermédiaire entre données et ViewModel
ViewModel : logique de présentation et conservation de l’état de l’écran
LiveData : observation automatique et respect du cycle de vie
RecyclerView : affichage performant d’une collection de données
Comprendre pourquoi il ne faut pas exécuter les opérations Room sur le thread principal. Room est conçu pour structurer l’accès à SQLite, mais les opérations potentiellement bloquantes doivent rester hors du thread UI pour préserver la fluidité de l’application. que ViewModel résout réellement :
lors d’une rotation de l’écran
lors d’un changement de configuration
lors d’une recréation de l’Activity
Comprendre aussi sa limite : ViewModel aide pour les changements de configuration, mais il ne remplace pas totalement la gestion du process death ; pour cela, il existe notamment le module Saved State for ViewModel. at attendu
L’application finale contient :
un champ pour le titre
un champ pour la description
un bouton d’ajout
une liste des notes existantes
une suppression par clic long
une persistance locale via Room 
## Architecture (MVVM)
Cette architecture suit le modèle MVVM et organise clairement la circulation des données entre l’interface utilisateur, la logique de présentation et la couche de persistance. Dans le sens descendant, MainActivity joue le rôle de vue : elle récupère les actions de l’utilisateur et délègue la logique au NoteViewModel. Le NoteViewModel ne dialogue pas directement avec la base ; il passe par le NoteRepository, qui centralise l’accès aux données. Ce repository utilise ensuite NoteDao, l’interface d’accès à la base Room/SQLite, pour exécuter les opérations de lecture, d’insertion ou de suppression.
Dans le sens remontant, les données stockées dans SQLite/Room sont exposées par le DAO sous forme de LiveData<List<Note>>. Cette donnée observable est transmise au Repository, puis au ViewModel, avant d’être observée par l’Activity. Dès qu’un changement survient dans la base, l’interface est automatiquement mise à jour, notamment dans le RecyclerView, sans avoir besoin de recharger manuellement les données.
Cette séparation apporte plusieurs avantages. Elle améliore d’abord la lisibilité, car chaque classe possède une responsabilité bien définie. Elle renforce ensuite la testabilité, puisque la logique métier et l’accès aux données sont isolés de l’interface graphique. Enfin, elle facilite la maintenance et l’évolution de l’application, car il devient plus simple d’ajouter de nouvelles fonctionnalités comme la recherche, la mise à jour ou la synchronisation avec une API distante. C’est précisément pour ces raisons que cette organisation est considérée comme une architecture moderne et robuste pour les applications Android.
## Stack Technique
- **Langage** : Java
- **Base de données** 
- **Composants d'Architecture** : ViewModel, LiveData
- **UI** : RecyclerView, CardView, Material Components
- **Traitement asynchrone** : ExecutorService (SingleThreadExecutor)

## Tests à réaliser
1. **Insertion** : Ajouter trois notes et vérifier qu'elles apparaissent immédiatement.
2. **Suppression** : Un clic long sur une note doit la faire disparaître.
3. **Persistance** : Fermer l'application et la rouvrir ; les notes doivent être présentes.
4. **Rotation** : Tourner l'écran (`Ctrl+F11`) ; la liste et la saisie en cours doivent rester intactes.
5. **Suppression Globale** : Cliquer sur "SUPPRIMER TOUTES LES NOTES" pour vider la base.

## Aperçu
<img width="385" height="954" alt="lab19" src="https://github.com/user-attachments/assets/60de80e2-e072-47d9-97be-09588e0828f4" />

<img width="438" height="920" alt="lab19 2" src="https://github.com/user-attachments/assets/d3d5f150-3ca5-4807-b5f0-a6dd5145cb26" />

<img width="427" height="1007" alt="lab19 3" src="https://github.com/user-attachments/assets/45858ec2-d7e0-42dc-93d1-7c65caf0b504" />

## Resultats attendus 

Room fournit une abstraction solide au-dessus de SQLite. et d’observer les données en respectant le cycle de vie du composant UI. serve l’état d’écran à travers les changements de configuration et encapsule la logique de présentation. affiche efficacement des listes de données en recyclant les vues hors écran. ette architecture est importante
Sans MVVM, les Activities deviennent rapidement trop volumineuses, difficiles à tester et fragiles.
Avec MVVM :
chaque classe a une responsabilité claire
l’UI est plus simple
les données sont mieux structurées
la maintenance devient plus facile
l’application résiste mieux aux changements de configuration
