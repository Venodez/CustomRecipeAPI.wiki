## Initialisation
```java
CustomShapelessRecipe recipe = new CustomShapelessRecipe(resultat, plugin);
```
**resultat** : ItemStack correspondant au résultat du craft.

**plugin** : Instance du plugin obtenable à partir de la classe Main.
## Ajout d'ingrédient
```java
recipe.addIngredient(item);
```
**item** : ItemStack correspondant à l'ingrédient voulu.
## Supression d'ingrédient
```java
recipe.removeIngredient(item);
```
**item** : ItemStack correspondant à l'ingrédient voulu.
## Obtention du résultat
```java
recipe.getResult();
```
Retourne l'ItemStack correspondant au résultat.
## Obtention des ingrédients
```java
recipe.getIngredients();
```
Retourne la liste d'ItemStack correspondant aux ingrédients.
## Activaction du craft
```java
recipe.register();
```