[Retour](../Guide.md#2-configuration)

# Saisies manuelles

Vous avez plusieurs paramètres à saisir manuellement avec des formats et types à respecter.
> [!WARNING]  
> Le nom respect du type des saisies entrainera un plantage !
Ces saisies se font directement via la déclaration de variables dans Python :

* Filtre activé par défaut (booléen)

```python
FiltreInsanite = False
```

* Liste des langues, la première est la principale (graphie stricte)

```python
ListeLangues = ['Anglais', 'Espagnol', 'Allemand', 'Italien']
```

* Paires de colles : en semaine paire le groupe A a les colles de la première paire et le groupe B celles de la deuxième (liste de liste, graphie stricte)

```python
Paires = [['Maths', 'Langues'], ['SII', 'Physique-Chimie']]
```

* Détails horaires des rotations - Les mêmes que le planning des rotations (liste de dictionnaire, format strict)
  * Nom : libre, ne sert que à détailler, valeur recommandée : matière
  * Jour : jour parmi Lundi / Mardi / Mercredi / Jeudi / Vendredi
  * Heure : Debut - Fin au format 'HHhmm - HHhmm'

```python
Rotation = [{'Nom': 'SI', 'Jour': 'Lundi', 'Heure': '10h00 - 12h30'},
            {'Nom': 'SI', 'Jour': 'Mercredi', 'Heure': '13h30 - 16h00'},
            {'Nom': 'SI', 'Jour': 'Jeudi', 'Heure': '16h30 - 19h00'},
            {'Nom': 'Physique', 'Jour': 'Mercredi', 'Heure': '13h30 - 16h30'}]
```

* Variant du coloscope (nombre)

```python
Variant = 3
```

* Nombre des colles de français (nombre)

```python
NombreDeCollesFr = 3
```

* Variant des colles de français
  * Nombre OU
  * Liste avec un variant (nombre) par colle

```python
VariantFr = 10
VariantFr = [10,5,3]
```

<center><a href="../Guide.md#3-exécution">Suivant</a></center>
