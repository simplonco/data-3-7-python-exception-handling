---
title: "3.7 Python - Exception handling - Solution"
description: "Apprends à lire les erreurs produites par Python et à les gérer dans ton code grâce aux exceptions."
show_toc: true
parent: "3.7 Python - Exception handling"
---

Voici une solution pour chaque exercice du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-3-7-python-exception-handling/blob/main/challenge.ipynb). Ce n'est pas la seule possible : si ton code produit le même résultat, il est tout aussi valable !

## Script 1

> Corrige ce script en utilisant la gestion des exceptions et sans modifier la liste.
>
> ```python
> list_integers = [1, 12, -45, 6, 27, 0, 24]
> for i in list_integers:
>   print(1/i)
> ```

```python
list_integers = [1, 12, -45, 6, 27, 0, 24]
for i in list_integers:
  try:
    print(1/i)
  except ZeroDivisionError:
    print("Impossible de diviser par 0")
```

Résultat :

```text
1.0
0.08333333333333333
-0.022222222222222223
0.16666666666666666
0.037037037037037035
Impossible de diviser par 0
0.041666666666666664
```

La liste contient un 0 : `1/0` déclenche une `ZeroDivisionError`. Le bloc `try` est placé **dans** la boucle : l'erreur est gérée pour cet élément seulement, et la boucle continue avec le suivant (24).

## Script 2

> Corrige ce script en utilisant la gestion des exceptions et sans modifier la liste.
>
> ```python
> list_integers = [1, 12, -45, 6, 27, 24]
> for i in range(10):
>   print(1/list_integers[i])
> ```

```python
list_integers = [1, 12, -45, 6, 27, 24]
for i in range(10):
  try:
    print(1/list_integers[i])
  except IndexError:
    print("Fin de la liste")
    break
```

Résultat :

```text
1.0
0.08333333333333333
-0.022222222222222223
0.16666666666666666
0.037037037037037035
0.041666666666666664
Fin de la liste
```

La liste ne contient que 6 éléments (indices 0 à 5) : `list_integers[6]` déclenche une `IndexError`. Comme il n'y a plus rien à lire après la fin de la liste, `break` sort de la boucle.

## Script 3

> Corrige ce script en utilisant la gestion des exceptions et sans modifier la liste.
>
> ```python
> list_integers = [1, 12, -45, 6, 27, 0, 24]
> for i in range(10):
>   print(1/list_integers[i])
> ```

```python
list_integers = [1, 12, -45, 6, 27, 0, 24]
for i in range(10):
  try:
    print(1/list_integers[i])
  except ZeroDivisionError:
    print("Impossible de diviser par 0")
  except IndexError:
    print("Fin de la liste")
    break
```

Résultat :

```text
1.0
0.08333333333333333
-0.022222222222222223
0.16666666666666666
0.037037037037037035
Impossible de diviser par 0
0.041666666666666664
Fin de la liste
```

Ce script cumule les deux erreurs précédentes. Un même `try` peut être suivi de plusieurs `except` : Python exécute celui qui correspond au type de l'erreur.

## Script 4

> Corrige ce script en utilisant la gestion des exceptions et sans modifier la liste.
>
> ```python
> list_words = ['hello', 'good morning', 'GOOD Evening', 34, 'Bye' ]
>
> for word in list_words:
>   print(word.upper())
> ```

```python
list_words = ['hello', 'good morning', 'GOOD Evening', 34, 'Bye' ]

for word in list_words:
  try:
    print(word.upper())
  except AttributeError:
    print(str(word).upper())
```

Résultat :

```text
HELLO
GOOD MORNING
GOOD EVENING
34
BYE
```

`34` est un nombre entier, pas une chaîne de caractères : il n'a pas de méthode `upper()`, d'où l'`AttributeError`. Dans le bloc `except`, on le convertit en chaîne avec `str()` avant de l'afficher.
