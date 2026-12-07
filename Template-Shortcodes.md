This shortcode is used to display meta information about your recipe. This information is displayed in small blocks that float to the left or right. To add meta blocks using this shortcode you can use the "include", "exclude", "left", or "right" options and then provide a list of info you want to display:

**include** — This will include the info blocks you give it, all aligned to the left.  
**exclude** — This will include the default info blocks (see below), excluding the ones you give it, all aligned to the left.  
**left** — This will include the info blocks you give it, all aligned to the left.  
**right** — This will include the info blocks you give it, all aligned to the right.  

So what can you include?

**author** — Display the recipe author's profile image and their name.  
**prep_time** — Display the prep time.  
**cook_time** — Display the cook time.  
**total_time** — Display the total time. If the recipe has no total time but has both a prep time and a cook time, they are added together.  
**difficulty** — Display the difficulty level.  
**servings** — Display the servings switcher tool. When the measurement system switcher is turned on, it's shown here too.  
**taxonomies** — Display the recipe's categories. With Cooked Pro, this also shows the cuisine, cooking method, diet and tags you've enabled.  
**allergens** — Display icons for the allergens selected on the recipe. Nothing is shown when no allergens are selected.  
**print** — Display the icon button to launch the print view.  
**fullscreen** — Display the icon button to launch full-screen mode.  
**rating** — Display the recipe's rating as stars or thumbs up/down, depending on the **Rating Type** setting. Logged-in users can rate recipes that aren't their own. Guests can rate when **Enable Guest Ratings** is on. _(Cooked Pro)_  
**favorite** — Display the favorite heart and how many times the recipe has been favorited. Logged-out visitors see a heart that links to your profile page, when one is set. _(Cooked Pro)_  
**ingredients** — Display the number of ingredients in the recipe. _(Cooked Pro)_  
**nutrition** — Display a chart of the recipe's fat, carbs and protein. Nothing is shown when none of these are entered. _(Cooked Pro)_  
**comments** — Display the number of approved comments. _(Cooked Pro)_  
**add_to_shopping_list** — Display the icon button to add the recipe to the shopping list. _(Cooked Pro)_  
**add_to_meal_plan** — Display the icon button to add the recipe to the meal planner. _(Cooked Pro)_  

**NOTE:** Author, difficulty, servings, prep time, cook time, total time, taxonomies, rating and favorite also need to be checked under **Global Recipe Toggles** in **Recipes > Settings > General**. If one is unchecked, its block shows nothing anywhere on your site. The rating settings are in **Recipes > Settings > User Engagement**.

Put it all together now!

Each info block needs to be separated by a comma. So for example, the following shortcode will display the _author_, _categories_, and _difficulty_ on the left, and then the _print_ and _fullscreen_ icons on the right:

```
[cooked-info left="author,taxonomies,difficulty" right="print,fullscreen"]
```

Or if you want to display the servings switcher on the left, cook times on the right:

```
[cooked-info left="servings" right="prep_time,cook_time,total_time"]
```

Or, with Cooked Pro, to display the rating, favorite heart, shopping list and meal planner buttons on the right:

```
[cooked-info left="author,print,fullscreen" right="rating,favorite,add_to_shopping_list,add_to_meal_plan"]
```

Or to display the default info blocks (author, servings, prep time, cook time, total time, taxonomies and allergens):

```
[cooked-info]
```


## [cooked-ingredients]

This shortcode is used to display the ingredients. There is just one option, and that is to hide the checkboxes that are shown by default. You can hide those by adding checkboxes="false" to the shortcode:

```
[cooked-ingredients]
[cooked-ingredients checkboxes="false"]
```

## [cooked-directions]

This shortcode is used to display the ingredients. There is just one option, and that is to hide the checkboxes that are shown by default. You can hide those by adding checkboxes="false" to the shortcode:

```
[cooked-directions]
[cooked-directions numbers="false"]
```

## [cooked-image]

This shortcode is used to display the featured image, if one is set.

```
[cooked-image]
```

## [cooked-nutrition]

This shortcode is used to display the nutrition facts label, if any nutrition information has been entered.

```
[cooked-nutrition]
```

## [cooked-gallery]

This shortcode is used to display the gallery, if one has been set or created on the Gallery tab.

```
[cooked-gallery]
```

Available options include "width", "ratio", "nav", and "allowfullscreen". _Width_ can be something like "300px" or "80%". _Ratio_ is the ratio of the images being displayed. Something like "16/9" or "5/4" works, or something more precise like "500/425". _Nav_ defaults to "true" and controls whether or not you want to display the navigation (arrows and bullets) on the gallery, and _Allowfullscreen_ defaults to "true" and enables or disables the full screen mode for the gallery.

```
[cooked-gallery width="300px" ratio="300/250" nav="false" allowfullscreen="false"]
```

## [cooked-excerpt]

This shortcode is used to display the excerpt, if one has been set.

```
[cooked-excerpt]
```

## [cooked-notes]

This shortcode is used to display the notes. There is just one option, and that is to show the header or title. You can show the header by adding show_header="true" to the shortcode:

```
[cooked-notes]
[cooked-notes show_header="true"]
```

## [cooked-next-previous]

This shortcode is used to display the Next and Previous Recipe navigation.

```
[cooked-next-previous]
```
