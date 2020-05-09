tbd.. (Roman)

This chapter outlines the interaction scenarios that can be fully handled thanks to the CIU. To


0. [User Authentication](#user_auth)  
0. [Product Identification](#prod_id)  
1. [Querying Fridge Inventory](#querying_fridge_inventory)  
2. [Ordering Food](#ordering_food)
3. [Querying Nutrition Facts](#querying_nutrition_facts)

---

## 0) User Authentication <a name="user_auth"/>
![Flowchart_0](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/user_authentication.png)

## 0) Product Identification <a name="prod_id"/>
![Flowchart_0](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/product_identification.png)



## 1) Querying Fridge Inventory <a name="querying_fridge_inventory"/>

|#   | Party     | Message  |
|:---|:----------|:---------|
|01  | Customer  | “Hey, what’s in my fridge?” |
|02  | Telegram  | “Here’s your current inventory: 1x Cheese, due on 12. May 2020 ; 2x Milk, due on 28. April 2020. Do you want the list sorted by due date (D)?”  |
|03  | Customer  | “D” |
|04  | Telegram  | “Here’s your current inventory: 2x Milk, due on 28. April 2020 ; 1x Cheese, due on 12. May 2020.”  |


![Flowchart_1](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/querying_fridge_inventory.png)



## 2) Ordering Food <a name="ordering_food"/>

|#   | Party     | Message  |
|:---|:----------|:---------|
|01  | Customer  | “Hey, I’d like to order Milk.” |
|02  | Telegram  | “There are several products that match your query: 1) Milk ; 2) Milk Drink (Chocolate). Which one do you mean?”  |
|03  | Customer  | “1” |
|04  | Telegram  | “1x Milk is going to be ordered. Do you agree?”  |
|05  | Customer  | “Yes” |
|06  | Telegram  | “Cool. Your purchase order number is 2105, expected delivery date is 05. May 2020”  |


![Flowchart_2](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/ordering_food.png)


## 3) Querying Nutrition Facts <a name="querying_nutrition_facts"/>

|#   | Party     | Message  |
|:---|:----------|:---------|
|01  | Customer  | “Hey, what are the nutrition values of Milk Drink (Chocolate)?” |
|02  | Telegram  | “Milk Drink (Chocolate) has: 15g sugar, 9% fat, ...” |

![Flowchart_3](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/querying_nutrition_facts.png)
