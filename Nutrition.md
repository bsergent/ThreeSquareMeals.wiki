The player has five nutrition meters: fruits, vegetables, grain, protein, and dairy. These can be viewed by typing the command _/nut_. The values for each food group meter will drop as time passes and can be refilled by eating food of the applicable food group. When the meters fall below a certain threshold (eighteen marks each by default), the player's maximum health begins to decrease as well to a minimum of three hearts.

![Nutrition meters in chat](http://dev.bukkit.org/media/images/90/997/nutritionMeters.png)

## Nutritional Decay
By default, each meter decreases by three marks every in-game day or twenty minutes. Each meter is measured out of twenty marks, so a full meter will be depleted in seven in-game days or a little over two hours.

## Health
Health is affected by nutrition levels ranging from three hearts to the normal ten hearts. If the player has at least 90% of his/her meters full, his/her health will be the full ten hearts. This is the equivalent of all five bars at eighteen marks or four meters full and the fifth at half full. So for example, if the player is eating all but one of the food groups, his/her maximum health will be nine hearts. If the player is only eating steak and nothing else, their health falls to four and a half hearts maximum. 

## Refilling the Meters
Players can refill the meters by simply eating foods in the needed food group. The foods vary in how many marks they refill and are listed below under the **Nutritional Values** heading. Since carrying around foods for each of the food groups would take up precious inventory space, ThreeSquareMeals adds [[cooking|cooking]] so that players can condense the different food groups all into one meal that has multiple portions or servings. 

## Nutritional Values
Values are per portion. For example, steak restores four marks to the protein meter if eaten all at once. If it is instead included in a meal, it will restore two marks for two portions.

Food | Hunger | Saturation | Portions | Fruit | Vegetable | Grain | Protein | Dairy
--- | --- | --- | --- | --- | --- | --- | --- | ---
Apple | 4 | 2.4 | 0.3 | 4 | 0 | 0 | 0 | 0
Steak | 8 | 12.8 | 2.0 | 0 | 0 | 0 | 4 | 0
Milk | 2 | 4.0 | 2.0 | 0 | 0 | 0 | 0 | 3
Mushroom Soup | 6 | 7.2 | 1.0 | 0 | 2 | 0 | 1 | 0
Wheat | 1 | 2.2 | 0.5 | 0 | 0 | 2 | 0 | 0