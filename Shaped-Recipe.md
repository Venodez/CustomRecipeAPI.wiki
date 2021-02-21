## Initialisation
```java
CustomShapedRecipe recipe = new CustomShapedRecipe(resultat, plugin);
```
**resultat** : ItemStack correspondant au résultat du craft.
## Ajout d'ingrédient
```java
recipe.setIngredient(chara, item);
```
**chara** : Caractère voulu.

**item** : ItemStack correspondant à l'ingrédient voulu.
## Création de la forme du craft
```java
recipe.shape(row1, row2, row3);
```
**row1** : String de taille 3 correspondant au 3 cases de la premier ligne. Il contient les caractères correspondant au ItemStack voulu.

**row2** : String de taille 3 correspondant au 3 cases de la deuxième ligne. Il contient les caractères correspondant au ItemStack voulu.

**row3** : String de taille 3 correspondant au 3 cases de la troisième ligne. Il contient les caractères correspondant au ItemStack voulu.
## Obtention de la forme
```java
recipe.getShape
````
Retourne une liste de String contenant les 3 lignes.
## Obtention de la correspondance caractère : ingrédient
```java
recipe.getIngredientMap();
```
Retourne un dictionnaire avec comme clés les caractères et comme valeurs les ingrédients
## Obtention du résultat
```java
recipe.getResult();
```
Retourne l'ItemStack correspondant au résultat.
## Activaction du craft
```java
recipe.register();
```