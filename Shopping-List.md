The shopping list turns the recipes your visitors pick into one combined list of ingredients, sorted by store aisle, that they can check off while they shop.

**Requires:** Cooked 1.18 and Cooked Pro 1.18 or newer.

***

## Turning it on

1. Go to **Recipes > Settings > Meal Planning**.
2. Under **Features**, check **Shopping list**.
3. Click **Save Changes**.

Logged-in users now have a **Shopping List** tab on their profile, right after **My Favorites**. This needs a profile page. If you don't have one yet, see [User Profiles](https://github.com/XjSv/Cooked/wiki/User-Profiles).

You can also show the shopping list on any page with this shortcode:

```
[cooked-shopping-list]
```

### Guest shopping list

To let visitors use the shopping list without an account, also check **Guest shopping list** under **Features**.

Guests can't open profile tabs, so add the `[cooked-shopping-list]` shortcode to a page and link to it from your menu.

**NOTE:** When the guest shopping list is off, visitors who aren't logged in are sent to your profile page (or the WordPress login screen) when they click the shopping list button.

***

## Adding the button to your recipes

Visitors add a recipe to their list with the basket icon. Add it to your recipe template with the `add_to_shopping_list` info block. For example:

```
[cooked-info left="author,print,fullscreen" right="rating,difficulty,favorite,add_to_shopping_list"]
```

The default recipe template doesn't include this block, so existing recipes won't show the button until you add it. Edit any recipe, add `add_to_shopping_list` to a `[cooked-info]` shortcode in the **Recipe Template**, then click **Save as Default**. Choose **Apply to All** to update your existing recipes as well. **Apply to All** replaces the template on every recipe, including any you changed by hand.

You can also place the button anywhere, such as in a post or a sidebar, with its own shortcode:

```
[cooked-add-to-list id="123"]
```

**id** — The recipe ID. Leave it out when the shortcode is on the recipe itself.

### How the button works

* The recipe is added with the number of servings the visitor picked in the servings switcher.
* While the recipe is on the list, the button shows as active. Click it again to remove the recipe.
* Adding a recipe that's already on the list updates its servings instead of adding it twice.

***

## Using the shopping list

### Recipes

The top of the list shows each recipe with its photo and a link back to it. Use **−** and **+** to change the servings. The ingredient amounts update to match. The trash icon removes the recipe and its ingredients.

Recipes added from the [Meal Planner](https://github.com/XjSv/Cooked/wiki/Meal-Planner) show the date they're planned for.

### Ingredients

Ingredients from all recipes are combined. If two recipes both need onions, the list shows one onion row with the total amount. Each row shows which recipes it came from.

Ingredients are grouped by aisle (see **Aisles** below). Click an aisle's name to collapse or expand it.

* **Check off an item:** Click the row. A progress bar shows how many items are done, for example "3 of 12 completed".
* **Move an item to another aisle:** Open the row's **⋯** menu and pick an aisle. **Reset aisle** puts it back where it was.
* **Remove an item:** Open the row's **⋯** menu and choose **Remove**. Removed recipe ingredients move to **Hidden items** at the bottom of the list, where you can restore them. Items you added yourself are deleted.
* **Add your own item:** Type it in the **Add an item** field, for example "paper towels", and press Enter.

If the connection drops while shopping, checked items are saved when the device reconnects.

### Toolbar

* **Metric / US Customary:** Switches the list between measurement systems. It appears only when **Enable "Measurement System Switcher"** is checked in **Recipes > Settings > General**.
* **Print:** Prints a clean copy of the list, with the print logo from your Cooked settings.
* **Menu:**
  * **Copy list** copies the list as plain text, ready to paste into a message or notes app.
  * **Clear checked** hides checked recipe ingredients and deletes checked items you added yourself.
  * **Clear all** empties the whole list. You'll be asked to confirm.

After you remove an item or clear the list, an **Undo** link appears for a moment in case you change your mind.

***

## Aisles

Each ingredient is sorted into one of these aisles:

Produce, Meat & seafood, Dairy & eggs, Bakery, Pantry, Baking, Spices, Canned & jarred, Frozen, Beverages, Household and Other.

Cooked Pro picks the aisle in this order:

1. The aisle the user chose from the row's **⋯** menu.
2. The aisle set on the ingredient in the recipe (see below).
3. A guess based on the ingredient's name, such as "milk" going to **Dairy & eggs**.
4. **Other**, when nothing matches.

### Setting aisles on your recipes

To choose the aisle for each ingredient yourself:

1. Go to **Recipes > Settings > Meal Planning**.
2. Under **Ingredient Aisle**, check **Show an aisle field on ingredients**.
3. Click **Save Changes**.

When you edit a recipe, each ingredient now has a shopping cart icon. Click it to choose the aisle.

**NOTE:** The automatic guess only understands English ingredient names. On sites in other languages, ingredients go to **Other** unless you set the aisle on the ingredient, or a developer adds keywords for your language. See [Shopping List & Meal Planner Filters](https://github.com/XjSv/Cooked/wiki/Shopping-List-&-Meal-Planner-Filters).

***

## Guest lists

* A guest's list is saved in their browser. It isn't shared between devices or browsers, and clearing browser data deletes it.
* A guest list holds up to 30 recipes. After that, guests are asked to log in to add more.
* When a guest logs in and opens their shopping list, the guest list is merged into their account's list.

***

## Shortcodes

### [cooked-shopping-list]

Shows the current visitor's shopping list.

```
[cooked-shopping-list]
```

**hide_print** — Hide the print button. Choose between "true" or "false". Set to "false" by default.  
**hide_manual** — Hide the **Add an item** field. Choose between "true" or "false". Set to "false" by default.

**EXAMPLE**

A list without the print button or the **Add an item** field:

```
[cooked-shopping-list hide_print="true" hide_manual="true"]
```

### [cooked-add-to-list]

Shows the add to shopping list button for one recipe.

```
[cooked-add-to-list id="123"]
```

**id** — The recipe ID. Leave it out when the shortcode is on the recipe itself.

***

## Limits

* Up to 100 recipes on a list (30 for guests).
* Up to 300 items you add yourself.
* Up to 1,000 servings per recipe.

Developers can change these. See [Shopping List & Meal Planner Filters](https://github.com/XjSv/Cooked/wiki/Shopping-List-&-Meal-Planner-Filters).

***

## Privacy

* Logged-in users' lists are saved to their user account on your site. Nothing is sent to other services.
* Guest lists stay in the visitor's browser. To show ingredient totals, the list is sent to your site in a one-time request that isn't saved.
* Shopping lists are included in WordPress's **Tools > Export Personal Data** and **Tools > Erase Personal Data**.
* Suggested text for your privacy policy is added to **Settings > Privacy > Policy Guide**.
* When a user account is deleted, its shopping list is deleted with it.
