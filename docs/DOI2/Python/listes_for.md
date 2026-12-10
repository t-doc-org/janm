<!-- Copyright 2025 Maxime Jan <maxime.jan@edufr.ch> -->
<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->

```{metadata}
exec:
  python:
    packages: [pygame-ce]
    env:
        PYGAME_HIDE_SUPPORT_PROMPT:
    files:
      pizzeria.sql:
      gift_red.png:
      gift_blue.png:
      gift_yellow.png:
      pacman.png:
      coin.png:
      roger.png:
      strawberry.png:
      banana.png:
      orange.png:
```

# Listes - Boucle for
Sur cette page, il est également possible d'utiliser Python avec la base de données de la pizzeria dont le schéma relationnel est donné ci-dessous.

```{image} images/pizzeria.png
:width: 75%
:alt: Schéma pizzeria
:align: center
```
```{exec} python
:name: pizzeria
:when: load
:class: hidden

import pathlib
import sqlite3

path = pathlib.Path('database.sqlite')
exists = path.exists()
db = sqlite3.connect(path)
if not exists:
  db.executescript(pathlib.Path('pizzeria.sql').read_text())

def execute_sql(request):
    results = db.execute(request).fetchall()
    if results == None or results == [] :
        return []
    if len(results[0]) == 1:
        return [x[0] for x in results]
    return results
```



## Parcourir chaque élément d'une liste
Quand on traite les éléments d'une liste, il est courant de vouloir exécuter la même opération **pour chacun** de ses éléments. Par exemple, si l'on récupère la liste de tous les noms d'utilisateur de notre plateforme, on pourrait vouloir écrire un message personnalisé **pour chaque** personne dans cette liste. En français, l'algorithme serait le suivant :

```{code-block} text
Récupérer la liste des noms d'utilisateurs dans la liste *noms*
Pour chaque nom dans la liste *noms*:
    Afficher "Bonjour" suivi du nom
```
En Python, l'instruction *Pour chaque ... dans ...* se traduit avec les mots-clefs `for ... in ...` comme dans l'exemple ci-dessous.

```{exec} python
:after: pizzeria

noms = execute_sql("SELECT nom FROM Utilisateur")
print(noms)

#Pour chaque nom dans la liste des noms
for nom in noms:
    print("Bonjour", nom)
```

Avec la boucle `for ... in ...`, les instructions indentées en dessous sont exécutées en boucle les unes après les autres pour chaque élément de la liste. La nouvelle variable définie après le `for` prend tour à tour la valeur de chaque élément de la liste placée après le `in`.

Ce concept s'illustre dans l'exemple ci-dessous où une liste de notes est définie, puis où le programme compte le nombre de notes insuffisantes.

```{exec} python
notes = [4.5, 5.75, 3.5, 4.25, 3, 5, 3.75, 4.5]
nb_insuffisantes = 0

#Pour chaque note dans la liste des notes
for note in notes:
    if note < 4:
        print(note, ": Tu peux faire mieux !")
        nb_insuffisantes = nb_insuffisantes + 1
    else:
        print(note, ": Bravo !")

print("Au total il y a", nb_insuffisantes, "notes insuffisantes")
```


Comme dernier exemple, lisez attentivement le programme ci-dessous. Celui-ci permet de calculer la quantité de pizzas "Margherita" commandées.

```{exec} python
:after: pizzeria

nb_marga = execute_sql("SELECT quantite FROM Pizza JOIN Commande ON Commande.id_pizza = Pizza.id_pizza WHERE nom = 'Margherita'")
print("Quantités commandées :", nb_marga)

total = 0

#Pour chaque quantité dans la liste des quantités
for n in nb_marga:
    total += n

print(total, "pizzas Margherita ont été commandées au total")
```


## Exercices

```{role} val(quiz-input)
:right: width: 7rem;
:check: lowercase trim
```

### Exercice {num1}`exercice-listes`
Pour chacun des programmes ci-dessous, indiquez ce que vaut la variable indiquée **à la fin** de
l'exécution. Répondez sans exécuter les programmes : parcourez la liste à la main, élément par
élément.

```````{quiz}
1.  {val}`21` Que vaut `total` ?
    ```{code-block} python
    nombres = [3, 7, 2, 9]
    total = 0
    for n in nombres:
        total = total + n
    ```

2.  {val}`3` Que vaut `compteur` ?
    ```{code-block} python
    mots = ["chat", "chien", "rat", "souris"]
    compteur = 0
    for m in mots:
        if len(m) > 3:
            compteur = compteur + 1
    ```

3.  {val}`6` Que vaut `resultat` ?
    ```{code-block} python
    notes = [3, 5, 4, 6]
    resultat = 0
    for note in notes:
        resultat = note
    ```

4.  {val}`24` Que vaut `produit` ?
    ```{code-block} python
    valeurs = [2, 3, 4]
    produit = 1
    for v in valeurs:
        produit = produit * v
    ```

5.  {val}`PYTHON` Que vaut `mot` ?
    ```{code-block} python
    lettres = ["P", "Y", "T", "H", "O", "N"]
    mot = ""
    for l in lettres:
        mot = mot + l
    ```
```````

````{solution}
1.  **21.** À chaque tour, la note est ajoutée au total : 0, puis 3, 10, 12 et enfin 21. C'est le
    schéma de l'**accumulateur**, que l'on retrouve dans presque tous les exercices de cette page.
2.  **3.** Seul `rat` fait 3 lettres ; `chat`, `chien` et `souris` en font plus de 3.
3.  **6.** Piège classique : l'instruction est `resultat = note` et non `resultat = resultat +
    note`. La variable est donc **écrasée** à chaque tour et ne conserve que la dernière valeur de
    la liste. Une seule lettre de différence, et le programme ne fait plus du tout la même chose.
4.  **24.** Même schéma que le n° 1, mais avec une multiplication. Notez que `produit` doit partir
    de **1** et non de 0 : en partant de 0, tout produit vaudrait 0.
5.  **PYTHON.** L'accumulateur fonctionne aussi avec du texte : `+` colle les chaînes les unes
    après les autres. La variable doit alors partir de la chaîne vide `""`.
````

### Exercice {num1}`exercice-listes`
Chacun des programmes suivants comporte au moins une erreur. Parfois, cette erreur fait directement buguer le programme avec un message d'erreur rouge. D'autres fois, le programme s'exécute correctement, mais son résultat n'est pas logique.


Corrigez chacun de ces codes de manière à ce qu'ils s'exécutent correctement et affichent un résultat logique.
1.  ```{exec} python
    :editor: 3a57b4f1-345c-4d8c-8d22-3e6e61e40698
    :reset: show
    #Affiche la liste des tâches à faire avec le texte TODO avant chaque tâche
    todo = ["Réviser math", "Devoir de français", "Apprendre Scedryk par coeur"]
    for tâche in todo:
        print("TODO :", todo)
    ```

2.  ```{exec} python
    :editor: 59f23471-e484-4cd5-823b-51f5d54133df
    :reset: show
    #Affiche et numérote la liste des sources pour un travail
    sources = ["wikipedia.org", "universalis.fr", "cnrtl.fr", "rts.ch"]

    num_source = 0

    for source in sources:
        print(num_source, ":", source)
    
    print("Au total il y a", num_source, "sources")
    ```
3.  ```{exec} python
    :editor: c7f3e429-0171-47e0-ada8-b184f65d4a5f
    :reset: show
    :after: pizzeria
    #Calcule le prix total de toutes les pizzas avec champignons
    prix = execute_sql("SELECT prix FROM Pizza WHERE description LIKE '%champignons%'")

    total = 0

    for prix:
        total = total + prix
    print("Prix total des pizzas avec champignons :", total, "CHF")

    ```

4.  ```{exec} python
    :editor: d2a4d8ed-c98d-4af5-9a55-5a022f69b29c
    :reset: show

    votes = ["oui", "non", "non", "oui", "oui", "non", "non", "oui", "non", "oui", "oui"]
    oui = 0
    non = 0
    for v in votes:
        if v == "oui":
            oui += 1
        elif v == "non":
            non += 1

        if oui > non:
            print("Les OUI l'emportent")
        elif non > oui:
            print("Les NON l'emportent")
        else:
            print("Egalité")
    ```


````{solution}
1.  ```{exec} python
    :linenos:
    #Affiche la liste des tâches à faire avec le texte TODO avant chaque tâche
    todo = ["Réviser math", "Devoir de français", "Apprendre Scedryk par coeur"]
    for tâche in todo:
        print("TODO :", tâche)
    ```

2.  ```{exec} python
    :linenos:
    #Affiche et numérote la liste des sources pour un travail
    sources = ["wikipedia.org", "universalis.fr", "cnrtl.fr", "rts.ch"]

    num_source = 0

    for source in sources:
        num_source += 1
        print(num_source, ":", source)
    
    print("Au total il y a", num_source, "sources")
    ```

3.  ```{exec} python
    :linenos:
    :after: pizzeria
    #Calcule le prix total de toutes les pizzas avec champignons
    prix = execute_sql("SELECT prix FROM Pizza WHERE description LIKE '%champignons%'")

    total = 0

    for p in prix:
        total = total + p
    print("Prix total des pizzas avec champignons :", total, "CHF")

    ```


4.  ```{exec} python
    :linenos:
    votes = ["oui", "non", "non", "oui", "oui", "non", "non", "oui", "non", "oui", "oui"]
    oui = 0
    non = 0
    for v in votes:
        if v == "oui":
            oui += 1
        elif v == "non":
            non += 1

    if oui > non:
        print("Les OUI l'emportent")
    elif non > oui:
        print("Les NON l'emportent")
    else:
        print("Egalité")
    ```
````


### Exercice {num1}`exercice-listes`
Complétez le programme ci-dessous afin qu'il affiche correctement l'itinéraire
de la manière suivante:

```{code-block} text
Début de l'itinéraire
Vas à Bulle
Vas à Riaz
Vas à Marsens
Vas à Echarlens
Vas à Charmey
Tu es arrivé!
```

```{exec} python
:editor: dc635abe-c4ee-4beb-badd-02733dff234e
:reset: show
itineraire = ["Bulle", "Riaz", "Marsens", "Echarlens", "Charmey"]

# Complétez le programme à partir de là
```

````{solution}
```{exec} python
:linenos:
itineraire = ["Bulle", "Riaz", "Marsens", "Echarlens", "Charmey"]
print("Début de l'itinéraire")
for ville in itineraire:
    print("Vas à", ville)
print("Tu es arrivé!")
```
````

### Exercice {num1}`exercice-listes`
Le programme ci-dessous définit deux listes contenant des gains et des pertes en CHF. Complétez-le avec **2** boucles `for ... in ...` de sorte qu'il affiche le solde final.

```{exec} python
:editor: 2dd6801e-37d0-491b-8807-c493ec8d8e78
:reset: show
gains = [100, 50, 200.25, 90.50, 80, 200]
pertes = [40, 59.95, 145]

# Complétez le programme à partir de là
```

````{solution}
```{exec} python
:linenos:
gains = [100, 50, 200.25, 90.50, 80, 200]
pertes = [40, 59.95, 145]
total = 0
for g in gains:
    total += g
for p in pertes:
    total -= p
print("Solde final :", total, "CHF")
```
````

### Exercice {num1}`exercice-listes`
Le programme ci-dessous récupère toutes les quantités de pizzas commandées. Sans toucher à la requête SQL, complétez le programme de sorte qu'il trouve la plus grosse commande. Pour cela, l'algorithme en français est le suivant :

```{code-block} text
Récupérer la liste des quantités commandées
Définir une variable commande_maximum avec une valeur négative
Pour chaque quantité dans la liste
    Si cette quantité est plus grande que commande_maximum
        commande_maximum prend la valeur de cette quantité
Afficher commande_maximum
```

```{exec} python
:after: pizzeria
:editor: 438b05b3-4329-4d29-bb65-d85bde77a3a9
:reset: show
quantités = execute_sql("SELECT quantite FROM Commande")

# Complétez le programme à partir de là
```


````{solution}
```{exec} python
:linenos:
:after: pizzeria
quantités = execute_sql("SELECT quantite FROM Commande")

commande_maximum = -1

for qte in quantités:
    if qte > commande_maximum:
        commande_maximum = qte
print("Maximum :", commande_maximum)
```
````


### Exercice {num1}`exercice-listes`
Le programme ci-dessous récupère le statut des commandes de pizza (`livrée`, `en livraison`, ou `en préparation`). Sans toucher à la requête SQL, complétez le programme Python de sorte qu'il affiche le nombre de commandes qui ont été livrées.


```{exec} python
:after: pizzeria
:editor: 7d29f613-0533-438c-b3ad-7039d1dba998
:reset: show
statuts = execute_sql("SELECT statut FROM Commande")

# Complétez le programme à partir de là
```


````{solution}
```{exec} python
:linenos:
:after: pizzeria
statuts = execute_sql("SELECT statut FROM Commande")
nb_livrées = 0
for statut in statuts:
    if statut == "livrée":
        nb_livrées += 1
print("Nombre de pizzas livrées :", nb_livrées)
```
````


### Exercice {num1}`exercice-listes`
```{exec} python
:name: python-liste-notes
:class: hidden
#L'arnaque du siècle
def execute_sql(request):
  if request == "SELECT note FROM Bulletin":
    return [3.6, 5.7, 3.6, 5.8, 2.2, 5.2, 2.4, 4.6, 2.8, 3.6, 3.8, 4.1]
  else:
    raise Exception("Invalid SQL request")
```
Pour cet exercice, une mini-base de données contient quelques notes stockées dans une table `Bulletin`. On peut les récupérer et les lire de la manière suivante :
```{exec} python
:after: python-liste-notes
notes = execute_sql("SELECT note FROM Bulletin")
print("Liste de notes :", notes)
```

Avec cette liste, calculez les valeurs suivantes :

1. Le nombre de bonnes notes (4.5 et plus).
2. La moyenne. On calcule une moyenne en additionnant toutes les valeurs, puis en les divisant par leur nombre.
3. La meilleure note obtenue.

```{exec} python
:after: python-liste-notes
:editor: 7b52a83c-340a-4748-8f66-4b415d06aef6
:reset: show
notes = execute_sql("SELECT note FROM Bulletin")

# Complétez le programme à partir de là
nb_bonnes_notes =
moyenne =
meilleure_note =

print("Il y a ", nb_bonnes_notes, "bonnes notes.")
print("La moyenne est de", moyenne)
print("La meilleure note obtenue est", meilleure_note)
```

````{solution}
```{exec} python
:linenos:
:after: python-liste-notes
notes = execute_sql("SELECT note FROM Bulletin")

#Calcul du nombre de bonnes notes
nb_bonnes_notes = 0
for note in notes:
    if note >= 4.5:
        nb_bonnes_notes += 1

#Calcul de la moyenne
moyenne = 0
for note in notes:
    moyenne += note
moyenne = moyenne / len(notes)

#Calcul de la meilleure note
meilleure_note = 0
for note in notes:
    if note > meilleure_note:
        meilleure_note = note

print("Il y a", nb_bonnes_notes, "bonnes notes.")
print("La moyenne est de", moyenne)
print("La meilleure note obtenue est", meilleure_note)

```
````


## Exercices avec Pygame

Les exercices suivants utilisent les listes et la boucle `for` dans de petits jeux Pygame. Toutes les fonctions utilisées sont décrites dans la [documentation du module](pygame_doc.md).

```{exec} python
:name: setup
:when:
:class: hidden
import tdoc.pygame
setup_canvas()
```

```{exec} python
:name: pygame_start
:when:
:class: hidden
:include: code/pygame_start.py
```

```{exec} python
:name: pygame_end
:when:
:class: hidden
:include: code/pygame_end.py
```

```{defaults} exec
:env: main
:after: setup pygame_start
:style: max-height: 25rem;
```

### Exercice {num1}`exercice-listes`
Le programme ci-dessous crée une liste de 5 cadeaux. La boucle de jeu est déjà écrite, mais aucun cadeau ne s'affiche.

1. Dans la boucle de jeu, ajoutez une boucle `for` qui dessine chaque cadeau de la liste.

   *Avant cela, essayez d'écrire simplement `cadeaux.draw()` dans la boucle de jeu. Que se passe-t-il ? Pourquoi ?*
2. Complétez la boucle de jeu pour que tous les cadeaux tombent vers le bas.
3. Pour aller plus loin : lorsqu'un cadeau sort de l'écran par le bas, il réapparaît en haut de l'écran (en `y = -50`), à une position horizontale au hasard. Il pleut alors des cadeaux sans fin.

```{exec} python
:then: pygame_end
:editor: de279a7f-2757-42ef-94f7-1faef52d71dd
:reset: show
cadeaux = [
  Actor("gift_red.png", 80, 50),
  Actor("gift_blue.png", 200, -60),
  Actor("gift_yellow.png", 320, 20),
  Actor("gift_red.png", 440, -120),
  Actor("gift_blue.png", 540, -10),
]

while True:
  refresh((25, 35, 80))

  # Complétez la boucle de jeu à partir de là
```

````{solution}
`cadeaux.draw()` provoque l'erreur `'list' object has no attribute 'draw'`. La méthode `draw()` appartient aux **acteurs**, pas aux listes : une liste ne sait pas se dessiner elle-même. Il faut donc la parcourir et dessiner les acteurs un par un.

```{code-block} python
cadeaux = [
  Actor("gift_red.png", 80, 50),
  Actor("gift_blue.png", 200, -60),
  Actor("gift_yellow.png", 320, 20),
  Actor("gift_red.png", 440, -120),
  Actor("gift_blue.png", 540, -10),
]

while True:
  refresh((25, 35, 80))

  for cadeau in cadeaux:
    cadeau.move(0, 2)
    # Pour aller plus loin
    if cadeau.get_top() > 600:
      cadeau.set_position(randint(40, 560), -50)
    cadeau.draw()
```
On peut aussi écrire deux boucles `for` séparées, une pour le déplacement et une pour le dessin : le résultat est le même.
````

### Exercice {num1}`exercice-listes`
Pac-Man, que l'on déplace avec les flèches du clavier, doit ramasser les 8 pièces d'or. La boucle `for` qui dessine les pièces et l'affichage du score sont déjà programmés.

1. Complétez la boucle `for` existante : si Pac-Man touche la pièce, le score augmente de 1.

   *Testez votre programme : que se passe-t-il lorsque Pac-Man reste immobile sur une pièce ?*
2. Corrigez ce problème : une pièce ramassée doit disparaître et ne plus rapporter de point. Utilisez pour cela `kill()`.
3. Pour aller plus loin : lorsque toutes les pièces ont été ramassées, affichez le texte `Bravo !` au centre de l'écran. Votre condition doit rester correcte si l'on ajoute des pièces à la liste.

```{exec} python
:then: pygame_end
:editor: 72251759-430b-460a-8edd-f4fe2ea5e413
:reset: show
pacman = Actor("pacman.png", 300, 300)
pieces = [
  Actor("coin.png", 100, 100),
  Actor("coin.png", 300, 80),
  Actor("coin.png", 500, 120),
  Actor("coin.png", 80, 300),
  Actor("coin.png", 520, 320),
  Actor("coin.png", 150, 500),
  Actor("coin.png", 300, 520),
  Actor("coin.png", 470, 480),
]
score = 0
txt_score = Text("Score : 0", 80, 30, (255, 255, 255))

while True:
  refresh((0, 0, 40))

  touches = get_pressed_keys()
  if "RIGHT" in touches:
    pacman.move(4, 0)
  if "LEFT" in touches:
    pacman.move(-4, 0)
  if "UP" in touches:
    pacman.move(0, -4)
  if "DOWN" in touches:
    pacman.move(0, 4)

  for piece in pieces:
    piece.draw()

  pacman.draw()
  txt_score.set_text(f"Score : {score}")
  txt_score.draw()
```

````{solution}
Sans `kill()`, la boucle de jeu tourne 60 fois par seconde : tant que Pac-Man touche la pièce, `collide()` renvoie `True` à chaque tour et le score augmente d'environ **60 points par seconde**. Une pièce *killed* n'est plus dessinée par `draw()` et `collide()` renvoie toujours `False` pour elle : elle ne rapporte donc qu'un seul point.

```{code-block} python
pacman = Actor("pacman.png", 300, 300)
pieces = [
  Actor("coin.png", 100, 100),
  Actor("coin.png", 300, 80),
  Actor("coin.png", 500, 120),
  Actor("coin.png", 80, 300),
  Actor("coin.png", 520, 320),
  Actor("coin.png", 150, 500),
  Actor("coin.png", 300, 520),
  Actor("coin.png", 470, 480),
]
score = 0
txt_score = Text("Score : 0", 80, 30, (255, 255, 255))
# Pour aller plus loin
txt_bravo = Text("Bravo !", 300, 300, (255, 200, 40), (0, 0, 40), 80)

while True:
  refresh((0, 0, 40))

  touches = get_pressed_keys()
  if "RIGHT" in touches:
    pacman.move(4, 0)
  if "LEFT" in touches:
    pacman.move(-4, 0)
  if "UP" in touches:
    pacman.move(0, -4)
  if "DOWN" in touches:
    pacman.move(0, 4)

  for piece in pieces:
    if pacman.collide(piece):
      score = score + 1
      piece.kill()
    piece.draw()

  pacman.draw()
  txt_score.set_text(f"Score : {score}")
  txt_score.draw()
  # Pour aller plus loin : len(pieces) plutôt que 8
  if score == len(pieces):
    txt_bravo.draw()
```
````

### Exercice {num1}`exercice-listes`
Roger a faim ! Dans ce jeu, une fraise apparaît sur le terrain toutes les 2 secondes, et Roger doit les manger avant qu'elles ne s'accumulent. Le déplacement de Roger avec les flèches et l'affichage du score sont déjà programmés. Complétez le programme étape par étape, en le testant après chaque étape.

1. **Apparition des fruits.** Avant la boucle de jeu, créez un Timer de 2 secondes et démarrez-le. Dans la boucle de jeu, lorsque ce Timer est terminé :
   - créez une fraise à une position aléatoire avec `Actor("strawberry.png", randint(30, 570), randint(80, 570))` ;
   - ajoutez-la à la liste `fruits` avec `append()` ;
   - redémarrez le Timer.
2. **Affichage.** Dessinez tous les fruits de la liste avec une boucle `for`. Une nouvelle fraise doit apparaître toutes les 2 secondes.
3. **Roger mange.** Écrivez une boucle `for` qui teste, pour chaque fruit, si Roger le touche. Si c'est le cas, le score augmente de 1 et le fruit est éliminé avec `kill()`. Puis, dans une **deuxième** boucle `for`, retirez de la liste avec `remove()` tous les fruits *killed* (`fruit.is_killed()` renvoie alors `True`).

   *Pourquoi deux boucles ? Lorsqu'on retire un élément d'une liste pendant qu'on la parcourt avec `for`, Python saute l'élément suivant. On marque donc d'abord les fruits mangés, puis on les retire dans une boucle à part.*
4. **Défaite.** Si 5 fruits ou plus attendent sur le terrain, Roger a perdu : le texte `Game over` s'affiche au centre de l'écran, Roger ne bouge plus et plus aucun fruit n'apparaît. Utilisez une variable `gameover` comme dans les TP Pygame.

   *Question : pourquoi faut-il vraiment retirer les fruits mangés de la liste pour que cette étape fonctionne ? Un simple `kill()` ne suffirait-il pas ?*
5. Pour aller plus loin :
   - le fruit qui apparaît est choisi au hasard parmi `"strawberry.png"`, `"banana.png"` et `"orange.png"` grâce à `choice()` ;
   - Roger ne peut pas sortir de l'écran ;
   - les fruits apparaissent de plus en plus vite.

```{exec} python
:then: pygame_end
:editor: 28559b0b-0dcb-4268-901e-a34e43329a81
:reset: show
roger = Actor("roger.png", 300, 300)
fruits = []
score = 0
txt_score = Text("Fruits mangés : 0", 110, 30, (0, 0, 0))

while True:
  refresh((140, 210, 100))

  touches = get_pressed_keys()
  if "RIGHT" in touches:
    roger.move(4, 0)
  if "LEFT" in touches:
    roger.move(-4, 0)
  if "UP" in touches:
    roger.move(0, -4)
  if "DOWN" in touches:
    roger.move(0, 4)

  roger.draw()
  txt_score.set_text(f"Fruits mangés : {score}")
  txt_score.draw()
```

````{solution}
Réponse à la question de l'étape 4 : un fruit *killed* n'est plus dessiné, mais il est toujours **dans la liste**. Avec `kill()` seulement, `len(fruits)` compterait aussi les fruits déjà mangés : la liste grandirait d'un fruit toutes les 2 secondes quoi que fasse Roger, et la partie serait perdue au bout de 10 secondes.

```{code-block} python
roger = Actor("roger.png", 300, 300)
fruits = []
score = 0
txt_score = Text("Fruits mangés : 0", 110, 30, (0, 0, 0))

# Étape 1
timer_fruits = Timer(2)
timer_fruits.start()

# Étape 4
gameover = False
txt_gameover = Text("Game over", 300, 300, (0, 0, 0), (255, 90, 20), 60)

while True:
  refresh((140, 210, 100))

  if gameover == False:
    touches = get_pressed_keys()
    if "RIGHT" in touches:
      roger.move(4, 0)
    if "LEFT" in touches:
      roger.move(-4, 0)
    if "UP" in touches:
      roger.move(0, -4)
    if "DOWN" in touches:
      roger.move(0, 4)

    # Étape 1 : un nouveau fruit toutes les 2 secondes
    if timer_fruits.is_finished():
      fruit = Actor("strawberry.png", randint(30, 570), randint(80, 570))
      fruits.append(fruit)
      timer_fruits.start()

    # Étape 3 : Roger mange les fruits qu'il touche...
    for fruit in fruits:
      if roger.collide(fruit):
        score = score + 1
        fruit.kill()
    # ... puis on retire les fruits mangés de la liste
    for fruit in fruits:
      if fruit.is_killed():
        fruits.remove(fruit)

    # Étape 4 : trop de fruits sur le terrain
    if len(fruits) >= 5:
      gameover = True

  # Étape 2
  for fruit in fruits:
    fruit.draw()

  roger.draw()
  txt_score.set_text(f"Fruits mangés : {score}")
  txt_score.draw()
  if gameover:
    txt_gameover.draw()
```
````
