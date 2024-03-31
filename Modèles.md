[Retour](./Guide#2-configuration)

Vous pouvez entrer le nom des matières comme vous le souhaitez, vous devez cependant vous assurer que CHACUN des éléments est configuré avec STRICTEMENT la même syntaxe. Ou bien vous gardez les valeurs prédéfinies.

1. Vous trouverez les modèles dans /Template

* Coloscope  
![alt text](image.png)

* EmploiDuTemps  
![alt text](image-2.png)
  * Première ligne  
  Jour / Heures
  * Autres lignes  
  Jour / Valeur de l'heure
  * Valeur permises
    * Jours parmi Lundi,Mardi,Mercredi,Jeudi,Vendredi
    * Détails des heures
      * Libre
      * Cours
      * Pause : Pause méridienne, trinome libre si libre l'heure d'après
      * Rotation : moitié de la classe libre, considère l'heure comme libre

* Planning  
Tableau des rotations de TD/TP au cours de l'année:
![alt text](./image-1.png)

  * Première ligne :
    * Semaine
    * Rotation : Rotation suivi du rang de cette rotation
  * Deuxième ligne : commentaire
  * Reste du tableau :
    * Semaine (nombre)
    * Reste : valeur parmi Cours (si toute la classe a cours) / Libre / Groupe de TD ou TP parmi [TP1,TP2,TP3,TDA,TDB]

* Groupes  
Liste des élèves (ne changez pas la première ligne, sauf Libre):
  * trinome : rang du trinôme (nombre)
  * rang : rang de l'élève dans son trinôme (a,b,c,d)  
  * Gr.TP : tier de classe auquel appartient l'élève
  * Gr.TD : moitié de classe auquel appartient l'élève
  * Gr.Colle : moitié de classe pour les colles
![alt text](./tutoriels/img/groupes.png)

2. Export des données
Maintenant que vos modèles sont configurés vous pouvez [exporter vos données vers des fichiers csv](../tutoriels/export_csv).

<center><a href="./Guide#3-exécution">Suivant</a></center>
