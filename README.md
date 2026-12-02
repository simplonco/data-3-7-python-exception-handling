---
title: "3.7 Python - Exception handling"
description: "Apprends à lire les erreurs produites par Python et à les gérer dans ton code grâce aux exceptions."
show_toc: true
---

## Introduction

Nous allons apprendre à gérer les cas d'erreurs avec Python. Car des erreurs, nous en avons souvent, et il est temps de s'en occuper.

## Objectifs

- ✅ Correctement lire les erreurs produites par Python
- ✅ Gérer ces erreurs dans notre code

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "3.6 Python - Modules"](https://simplonco.github.io/data-3-6-python-modules/)

## Connaissances théoriques

### Lire les codes erreurs

Quand on commence à coder, on a souvent peur de créer des erreurs, des bugs. Pourtant, ça fait partie du métier. Personne n'écrit un script sans faire aucune erreur. Avec le temps et l'expérience, on en fait moins, mais on en fait quand même. L'important n'est pas de faire un code parfait du premier coup. L'important est plutôt de savoir lire les codes erreurs pour les corriger... ou les anticiper !

Demandons à python un premier calcul : 12 divisé par 0. J'obtiens une erreur :

![](images/erreur-division-par-zero.png)

Tout d'abord, dédramatisons. J'ai fait une erreur, mais ce n'est pas grave. Mon ordinateur ne brûle pas et je n'ai rien cassé. C'est juste une erreur.  
Ensuite, lisons cette erreur. Python nous donne des indications sur cette erreur :

* la position de l'erreur dans mon code, ici en ligne 3. Évidemment notre script est tout petit. Mais dans les grands codes, c'est une information importante.
* le code erreur `ZeroDivisionError`, accompagné d'une explication sur l'erreur. Ici, le message est très clair : j'ai fait une division par zéro.
* Enfin, Google Colab est gentil : il met directement une recherche de cette erreur sur Stack Overflow pour voir si d'autres personnes ont eu le même problème, et comment ils l'ont résolu.

Stack Overflow est le forum internet qui fait référence pour les langages de développement. **Attention, c'est un forum participatif. Certaines solutions ne sont donc pas bonnes...**  
Le principe est que quelqu'un pose une question sur une erreur, et les autres répondent. Ça paraît évident, mais autant le préciser : **le code du premier message ne fonctionne jamais** ! En effet, puisque la personne a une erreur. Il faut donc regarder si on a la même erreur que cette personne, et regarder les solutions dans les messages en dessous.
{:.alert-info}

### Exceptions handling

Il s'agit maintenant de gérer ces erreurs via des exceptions.

Pour cela, tu pourrais le faire à la main, en vérifiant que `x` est différent de zéro :

```python
x = 0
print("hello")
if x != 0:
  print(12 / x)
else:
  pass
```

Mais il est plus propre d'attraper l'exception au vol. Ici, nous indiquons à Python "*Essaye d'exécuter ce code, et s'il y a une erreur, va dans l'exception*" :

```python
x = 0
print("hello")

try:
  print(12 / x)
except :
  print("warning, you are trying to divide by 0")
```

Seulement, Python va attraper toutes les erreurs. Ça peut masquer d'autres types d'erreurs. Nous pouvons donc les gérer par code erreur :

```python
x = 0

try:
  print(12/x)
except ZeroDivisionError:
  print("warning, you're trying to divide by 0")

# warning, you're trying to divide by 0
```

Mon erreur a bien été prise en compte !  
Et si j'ai un autre cas d'erreur ? Alors j'aurai quand même une erreur.

![](images/autre-erreur-non-geree.png)

**Try except examples**

[https://www.w3schools.com/python/python_try_except.asp](https://www.w3schools.com/python/python_try_except.asp)
{:.alert-info}

## Quiz

![](images/quiz-stack-overflow.png)

{% capture quiz_data %}
[{"question": "Sur l'image ci-dessus provenant de Stack Overflow, où se trouve la solution ?", "options": ["En bleu", "En vert", "En rouge"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## Challenge

Ouvre [3.7 Python - Exception handling](https://colab.research.google.com/github/simplonco/data-3-7-python-exception-handling/blob/main/challenge.ipynb), fais une copie, et essaye de corriger toutes les erreurs grâce à la gestion d'exceptions.

Tu trouveras aussi tous les exercices du notebook ci-dessous.

Corrige chacun des scripts ci-dessous **en utilisant la gestion des exceptions** et **sans modifier les listes** : chaque script doit s'exécuter jusqu'au bout, sans s'arrêter sur une erreur.

### Script 1

```python
list_integers = [1, 12, -45, 6, 27, 0, 24]
for i in list_integers:
  print(1/i)
```

### Script 2

```python
list_integers = [1, 12, -45, 6, 27, 24]
for i in range(10):
  print(1/list_integers[i])
```

### Script 3

```python
list_integers = [1, 12, -45, 6, 27, 0, 24]
for i in range(10):
  print(1/list_integers[i])
```

### Script 4

```python
list_words = ['hello', 'good morning', 'GOOD Evening', 34, 'Bye' ]

for word in list_words:
  print(word.upper())
```

### Critères de réussite

* Toutes les missions ont été réalisées

---

[Voir la solution](solution){:.alert-info}
