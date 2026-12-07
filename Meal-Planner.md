The meal planner gives logged-in users a weekly calendar for planning their meals. They can fill each day with recipes from your site and send the whole week to their [Shopping List](https://github.com/XjSv/Cooked/wiki/Shopping-List) in one click.

**Requires:** Cooked 1.18 and Cooked Pro 1.18 or newer. Users must be logged in. Guests can't use the meal planner.

***

## Turning it on

1. Go to **Recipes > Settings > Meal Planning**.
2. Under **Features**, check **Meal planner**.
3. Click **Save Changes**.

Logged-in users now have a **Meal Planner** tab on their profile. This needs a profile page. If you don't have one yet, see [User Profiles](https://github.com/XjSv/Cooked/wiki/User-Profiles).

You can also show the meal planner on any page with this shortcode:

```
[cooked-meal-planner]
```

Visitors who aren't logged in see a login form in its place.

### Meal slots

The planner has four meals a day: **Breakfast**, **Lunch**, **Dinner** and **Snack**. To hide any of them, uncheck it under **Meal Slots** in the same settings tab.

Meals already planned in a hidden slot are kept. Turn the slot back on and they show up again.

***

## Adding the button to your recipes

Visitors add a recipe to their plan with the calendar icon. Add it to your recipe template with the `add_to_meal_plan` info block. For example:

```
[cooked-info left="author,print,fullscreen" right="rating,difficulty,favorite,add_to_shopping_list,add_to_meal_plan"]
```

The default recipe template doesn't include this block, so existing recipes won't show the button until you add it. Edit any recipe, add `add_to_meal_plan` to a `[cooked-info]` shortcode in the **Recipe Template**, then click **Save as Default**. Choose **Apply to All** to update your existing recipes as well. **Apply to All** replaces the template on every recipe, including any you changed by hand.

You can also place the button anywhere with its own shortcode:

```
[cooked-add-to-plan id="123"]
```

**id** — The recipe ID. Leave it out when the shortcode is on the recipe itself.

### How the button works

Clicking the button opens a small window where the user picks:

* **Date:** The day to plan the recipe for. Today is selected by default.
* **Servings:** Filled in with the servings picked in the recipe's servings switcher.
* **Meal:** Breakfast, Lunch, Dinner or Snack.

Visitors who aren't logged in are sent to your profile page (or the WordPress login screen) to log in first.

***

## Using the meal planner

The planner shows one week at a time, with a row for each day and a column for each meal. The week starts on the day set under **Week Starts On** in **Settings > General**.

* Use the arrows to move to the previous or next week.
* Click **Today** to jump back to the current week.

### Planning a meal

1. Click **+** in the day and meal you want to fill.
2. Type in the **Search recipes** box and pick a recipe from the results.
3. Check the date, servings and meal, then click **Add to meal plan**.

You can also search first and pick a recipe, then choose the day and meal in the window that opens.

Search shows only published recipes. Password-protected recipes don't appear.

### Changing a meal

Each planned meal shows the recipe's photo, a link to the recipe and the number of servings. Open its **⋯** menu to:

* **Edit** — Change the date, meal or servings.
* **Copy** — Plan the same recipe on another day or meal, for leftovers or a weekly favorite.
* **Remove** — Take it off the plan.

***

## Sending a week to the shopping list

When the [Shopping List](https://github.com/XjSv/Cooked/wiki/Shopping-List) is also turned on, the planner shows an **Add this week to shopping list** button.

It adds every recipe planned for the week you're viewing to the shopping list, with the servings from the plan. On the list, each recipe shows the date it's planned for. If you have a profile page, the user is then taken to their **Shopping List** tab.

If the plan changes, click the button again to update the list:

* Changed servings are updated.
* Meals removed from that week's plan are removed from the list.
* Recipes added from recipe pages, and meals from other weeks, aren't touched.

***

## Shortcodes

### [cooked-meal-planner]

Shows the current user's meal planner. Logged-out visitors see a login form.

```
[cooked-meal-planner]
```

### [cooked-add-to-plan]

Shows the add to meal plan button for one recipe.

```
[cooked-add-to-plan id="123"]
```

**id** — The recipe ID. Leave it out when the shortcode is on the recipe itself.

***

## Limits

* Past meals are kept for 90 days, then removed automatically.
* Meals can't be added more than 90 days in the past.
* Up to 10 recipes in each meal.
* Up to 366 days with meals planned.
* Up to 1,000 servings per recipe.

Developers can change these. See [Shopping List & Meal Planner Filters](https://github.com/XjSv/Cooked/wiki/Shopping-List-&-Meal-Planner-Filters).

***

## Privacy

* Meal plans are saved to the user's account on your site. Nothing is sent to other services.
* Meal plans are included in WordPress's **Tools > Export Personal Data** and **Tools > Erase Personal Data**.
* When a user account is deleted, its meal plan is deleted with it.
