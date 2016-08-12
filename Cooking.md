Cooking makes up for not carrying around a single stack of food and is half the fun of the plugin. It allows you to combine ingredients to create meals that fill multiple nutrition meters, and to create foods with higher hunger and saturation values than normally attainable. You can then combine similar meals to create larger meals with higher portion values, akin to the stack size of regular food.

## Attributes

Meals acquire the attributes of their ingredients with an additional bonus. Explanations of each attribute are written below.

* **Portions** are servings or stack size. This number is how many times you can eat the meal before it turns into an empty bowl.
* **Hunger** is the number of shanks the meal fills on you hunger bar each time you eat it.
* **Saturation** is the amount of saturation the meal provides each time you eat it.
* **Nutrition** are the values added to your nutrition meters each time the food is eaten.
* **[[Aftertastes|Aftertaste]]** have yet to be added but will be similar to short potion effects.

## Algorithm
The resulting meal is almost an average of the ingredients with an extra bonus for preparing them. 

* Portions = the sum of the portion sizes of each ingredient is rounded up. 
* Hunger = the sum of the hunger values of each ingredient multiplied by 1.3, divided by the number of portions, and then rounded.
* Saturation = the sum of the saturation values of each ingredient multiplied by 1.5, divided by the number of portions, and then truncated to a single decimal place.
* Nutrition = each nutrition value is divided by the portion size and then rounded up.

Here is the actual code used by ThreeSquareMeals, accurate as of v0.3.0.

    float portions = 0.0f;
    int hunger = 0;
    float saturation = 0.0f;
    int[] nutrition = new int[Nutrition.NUMOFNUTS];
    
    // Sum ingredient attributes
    for (int i : ingredientSlots) {
        if (contents[i] != null) {
            hunger += Nutrition.valueOf(contents[i].getType().toString()).hunger;
            saturation += Nutrition.valueOf(contents[i].getType().toString()).saturation;
            portions += Nutrition.valueOf(contents[i].getType().toString()).portions;
            for (int n = 0; n < Nutrition.NUMOFNUTS; n++) {
                nutrition[n] += Nutrition.valueOf(contents[i].getType().toString()).nutrition[n];
            }
        }
    }
    
    // Calculate new attributes
    portions = (float) Math.ceil(portions);
    hunger = (int) Math.round(hunger * 1.3f / portions);
    saturation = saturation * 1.5f / portions;
    saturation = Math.round(saturation * 10) / 10f;
    for (int n = 0; n < Nutrition.NUMOFNUTS; n++) {
        nutrition[n] = (int) Math.ceil(nutrition[n] / portions);
    }

## Related
Next, you'll want to read about [[nutrition]] and look at the table of values.