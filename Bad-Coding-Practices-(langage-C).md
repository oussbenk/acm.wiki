Ceci est une liste **non exhaustive** de mauvaises pratiques de codage en langage C.

## 1. Déclaration de variable lors de l'utilisation des blocs d'instructions
En langage C (norme ANSI-C dite aussi C-89), il est interdit de déclarer le type du compteur dans la boucle `for`. 

Ceci est accepté dans le langage C++ (voire la norme C-99) et peut passer durant la compilation sur votre machine.

```c
for(int i; i<10; i++){   //interdit en norme ANSI-C
```
Les variables doivent être déclarées en premier lieu avant d'être utilisées.

## 2. Déclaration de tableau avec une taille variable
```c
   int n=100;
   int Tab[n];  //interdit en C (norme ANSI-C)

/* la taille d'un tableau statique doit être connue depuis la phase de compilation;
   une constante peut être utilisée également pour définir la capacité du tableau. */
   int Tab[100];
```

## 3. Utilisation de type booléen
En C, **il n'existe pas de type booléen**. L'utilisation de la bibliothèque `<stdbool.h>` est permise en norme C-99.

Cependant, **ceci est non conforme à la norme ANSI-C**.

## 4. Utilisation de `getchar` en fin du programme
Eviter l'utilisation de `getchar()` (attente de saisie d'un caractère pour sortir de la console) en fin du programme main.

Ceci conduit à une attente d'exécution sur le serveur PC^2 et à un **dépassement de temps d'exécution permis** (l'erreur "_Time Limit Exceeded_" sera envoyée).