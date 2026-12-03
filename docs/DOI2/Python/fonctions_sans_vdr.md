<!-- Copyright 2025 Maxime Jan <maxime.jan@edufr.ch> -->
<!-- SPDX-License-Identifier: CC-BY-NC-SA-4.0 -->

# Fonctions sans valeur de retour

## Qu'est-ce qu'une fonction ?
Dans un programme, certains blocs d'instructions doivent être réutilisés à plusieurs endroits. On peut par exemple imaginer une dizaine d'instructions permettant de vérifier qu'un mot de passe est suffisamment robuste (au moins 12 caractères, une majuscule, un caractère spécial, etc.). Ces instructions devront non seulement être utilisées lors de l'inscription d'un nouvel utilisateur, mais également lors du changement de mot de passe.

On pourrait simplement copier/coller ces dix lignes à ces deux endroits du programme. Dès lors, le programme pourrait être représenté avec le schéma ci-dessous, dans lequel les cases bleues représentent le même code dupliqué à deux endroits différents.

```{image} images/func_copy_paste.png
:width: 25%
:alt: Schéma d'un programme
:align: center
```


Toutefois, recopier les mêmes instructions plusieurs fois vient avec des désavantages
 - Si le code doit être modifié, il faudra aller le changer partout où il a été copié/collé
 - Du point de vue d'un programmeur qui découvre le code, il n'est pas clair au 1er coup d'oeil que ces lignes copiées/collées sont les mêmes et qu'elles doivent le rester
 - Pour ce même programmeur, l'utilité de ces lignes n'est pas directement claire non plus : il devra les lire pour les analyser et les comprendre.


Pour pallier ces problèmes, le code utilisé 2x ne doit pas être copié/collé, mais déplacé "en marge" du programme principal dans une **fonction**. Lorsque, dans notre programme, on souhaite utiliser ces instructions mises en marge, on ne fait alors qu'un appel à cette fonction. Le programme ressemblera dès lors à cela :

```{image} images/func_side.png
:width: 50%
:alt: Schéma d'un programme
:align: center
```

Avec cela, lorsqu'on modifie une fois le code à réutiliser, la modification impactera tous les appels de fonction. De plus, le nom de la fonction (ici `F`) devrait être significatif et nommer l'action effectuée par la fonction. Dans l'exemple de la vérification de sécurité du mot de passe, la fonction aurait pu avoir comme nom `vérifie_sécurité_mdp`. Ainsi, avec une fonction, le programme devient plus lisible et est plus facilement modifiable.

## Définir une fonction

Les fonctions se définissent en général dans un fichier distinct, ou, pour ce cours, au début du code. Le mot-clef permettant de définir une fonction est `def`. Celui-ci est suivi du nom de la fonction puis d'une paire de parenthèses (vides pour l'instant) et de deux-points. Les instructions indentées sous la définition constituent le *corps* de la fonction, c'est-à-dire le bloc d'instructions à exécuter lorsque la fonction est appelée.

Dans l'exemple ci-dessous, on définit une fonction nommée `affiche_salutations` dont le corps affiche simplement 2 textes.

```{exec} python
:linenos:
def affiche_salutations():
    print("Bonjour")
    print("Comment allez-vous ?")
```

Lorsqu'on exécute ce code, rien ne se passe. En effet, ici la fonction `affiche_salutations` a été définie, mais **jamais appelée**. Pour appeler une fonction, on écrit simplement son nom suivi d'une paire de parenthèses. Dans l'exemple ci-dessous, la fonction est appelée 2x à différents endroits du programme.

```{exec} python
:linenos:
def affiche_salutations():
    print("Bonjour")
    print("Comment allez-vous ?")

print("Début du programme")
affiche_salutations()
print("Pouvez-vous répéter svp, je n'ai pas compris")
affiche_salutations()
```

## Fonction avec paramètres
Les fonctions peuvent être *paramétrées*. C'est-à-dire que leur exécution va dépendre de valeurs qui seront précisées au moment de l'appel. Par exemple, une fonction `calcul_et_affiche_aire_triangle` doit pouvoir être paramétrée par la base et la hauteur du triangle. Ces paramètres se placent entre les parenthèses de la définition de la fonction et sont séparés par une virgule. Ils peuvent ensuite être réutilisés dans le corps de la fonction.

```{exec} python
:linenos:
def calcul_et_affiche_aire_triangle(base, hauteur):
    aire = base * hauteur / 2
    print("L'aire d'un triangle de", base, "de base et", hauteur, "de hauteur est de", aire)
```

On peut maintenant appeler cette fonction en précisant obligatoirement les valeurs des paramètres entre les parenthèses.
```{exec} python
:linenos:
def calcul_et_affiche_aire_triangle(base, hauteur):
    aire = base * hauteur / 2
    print("L'aire d'un triangle de", base, "de base et", hauteur, "de hauteur est de", aire)

calcul_et_affiche_aire_triangle(10, 20)
calcul_et_affiche_aire_triangle(20, 10)
calcul_et_affiche_aire_triangle(35, 54)
```


## Exercices

```{role} ordre(quiz-input)
:right: width: 8rem;
:check: uppercase remove
```

```{role} nb(quiz-input)
:right: width: 5rem;
:check: trim
```

### Exercice {num1}`exercice`
Définir une fonction et l'appeler sont deux choses différentes, et les lignes d'un programme ne
s'exécutent plus forcément de haut en bas. Lisez attentivement le programme ci-dessous et
répondez **sans l'exécuter**.

```{code-block} python
:linenos:
def bonjour():
    print("B")
    print("C")

print("A")
bonjour()
print("D")
bonjour()
print("E")
```

```{quiz}
:style: max-width: 36rem;
1. {ordre}`ABCDBCE`
Dans quel ordre les lettres s'affichent-elles ? Écrivez-les à la suite, sans espaces.

2. {nb}`5`
Quelle est la **première** ligne exécutée par le programme ?

3. {nb}`2`
Combien de fois la ligne 3 est-elle exécutée ?

4. {nb}`1`
Combien de fois la ligne 5 est-elle exécutée ?
```

````{solution}
La réponse est **ABCDBCE**.

Les lignes 1 à 3 ne font que **définir** la fonction : elles ne s'exécutent pas au moment où
Python les lit. La première ligne réellement exécutée est donc la **ligne 5**, qui affiche `A`.

Arrivé à la ligne 6, Python saute dans le corps de la fonction, exécute les lignes 2 et 3
(`B` puis `C`), **revient** à la ligne 6, puis continue avec la ligne 7 (`D`). Le deuxième appel,
ligne 8, refait exactement le même détour : `B` puis `C` à nouveau. Enfin la ligne 9 affiche `E`.

Les lignes 2 et 3 s'exécutent donc **deux** fois chacune, alors qu'elles ne sont écrites qu'une
seule fois : c'est précisément l'intérêt d'une fonction.
````

### Exercice {num1}`exercice`
Le code ci-dessous définit 3 fonctions. Il contient également un petit programme demandant à l'utilisateur son humeur de 1 à 10 (10 étant la meilleure humeur possible). Complétez le programme **uniquement en appelant les fonctions** adéquates.

```{exec} python
:editor: 8bd06c18-f34a-4354-b2a9-21bff0a7dfa4
:reset: show
def affiche_content():
    print("😊")

def affiche_neutre():
    print("😐")

def affiche_triste():
    print("😢")

humeur = int(input("De 1 à 10, comment vas-tu ?"))

if humeur < 3:

elif humeur < 6:

else:
```

````{solution}
```{exec} python
:linenos:
def affiche_content():
    print("😊")
def affiche_neutre():
    print("😐")
def affiche_triste():
    print("😢")

humeur = int(input("De 1 à 10, comment vas-tu ?"))

if humeur < 3:
    affiche_triste()
elif humeur < 6:
    affiche_neutre()
else:
    affiche_content()
```
````

### Exercice {num1}`exercice`
Le programme ci-dessous appelle 2 fonctions qui n'existent pas. Définissez les et complétez leur corps avec un texte approprié de manière que le programme fonctionne affiche :

```{code-block} text
Bombe amorcée
TIC
TAC
TIC
TAC
...
TIC
TAC
BOOOOOM
```

```{exec} python
:editor: 0227b8dc-903a-40cc-8d7e-36e790c8c51e
:reset: show
#Définissez vos fonctions ici

compteur = 10
print("Bombe amorcée")
while compteur > 0:
    compteur -= 1
    tic_tac()
explosion()
```

````{solution}
```{exec} python
:linenos:
def tic_tac():
    print("TIC")
    print("TAC")

def explosion():
    print("BOOOOOM")

compteur = 10
print("Bombe amorcée")
while compteur > 0:
    compteur -= 1
    tic_tac()
explosion()
```
````



### Exercice {num1}`exercice`
Définissez une fonction nommée `calcule_et_affiche_aire_cercle`, paramétrée par le rayon $r$ du cercle. L'aire peut être calculée par la formule $\pi \cdot r^2$. Utilisez la valeur `3.14` pour $\pi$. Appelez ensuite la fonction pour afficher l'aire de cercles de 3, 10 et 80 de rayon.

```{exec} python
:editor: ae835da7-d2eb-4165-804e-43f829603916
:reset: show
#Ecrivez votre code ici

```

````{solution}
```{exec} python
:linenos:
def calcule_et_affiche_aire_cercle(rayon):
    aire = 3.14 * rayon ** 2
    print("L'aire est de", aire)

calcule_et_affiche_aire_cercle(3)
calcule_et_affiche_aire_cercle(10)
calcule_et_affiche_aire_cercle(80)
```
````


### Exercice {num1}`exercice`
Définissez une fonction nommée `affiche_prévision_météo` paramétrée par une température (en °C) et une pression (en hPa). En fonction de ces deux paramètres, le corps de la fonction affichera différents textes :

- Si la température est supérieure à 25 et que la pression est supérieure à 1015 : `Grand ciel bleu`.

- Si la température est inférieure ou égale à 0 : `Froid glacial`.

- Si la pression est inférieure à 1000 ou que la température est supérieure à 30 : `Temps orageux`.

- Dans les autres cas : `Météo changeante`.

Appelez finalement cette fonction pour afficher les prévisions pour une température de 27 °C et une pression de 1011 hPa, puis pour 15 °C et 990 hPa.
```{exec} python
:editor: fb686542-d77d-4ef5-9393-eee131e686c8
:reset: show
#Ecrivez votre code ici

```

````{solution}
```{exec} python
:linenos:
def affiche_prévision_météo(temperature, pression):
    if temperature > 25 and pression > 1015:
        print("Grand ciel bleu")
    elif temperature <= 0:
        print("Froid glacial")
    elif pression < 1000 or temperature > 30:
        print("Temps orageux")
    else:
        print("Météo changeante")

affiche_prévision_météo(27, 1011)
affiche_prévision_météo(15, 990)
```
````

### Exercice {num1}`exercice`
La fonction `affiche_livret` définie ci-dessous permet d'afficher le livret de multiplication du nombre donné en paramètre. Sans toucher au corps de cette fonction, et en ne l'appelant qu'une seule fois, complétez le programme de manière à afficher tous les livrets de multiplication de 2 à 10.

```{exec} python
:editor: 5b2cb115-217b-4e72-8ad3-e4beaced781a
:reset: show
def affiche_livret(n):
    print("Affichage du livret de", n)
    i = 2
    while i <= 10:
        print(i, "x", n, "=", i*n)
        i += 1
    
#Complétez le programme ici
```

````{solution}
```{exec} python
:linenos:
def affiche_livret(n):
    print("Affichage du livret de", n)
    i = 2
    while i <= 10:
        print(i, "x", n, "=", i*n)
        i += 1
    
multiple = 2
while multiple <= 10:
    affiche_livret(multiple)
    multiple += 1
```
````


