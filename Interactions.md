This chapter outlines three interaction scenarios that can be fully handled thanks to the CIU. Since the processes were analysed atomically, two subprocesses are modelled separately in order to benefit from reusability in the main processes. The occurrence of subprocesses in main processes are signalised using a coloured task box. The chapter structures as follows:

- Main-Processes
  1. [Querying Nutrition Facts](#querying_nutrition_facts)  
  2. [Ordering Food](#ordering_food)
  3. [Querying Fridge Inventory](#querying_fridge_inventory)

- Sub-Processes
  1. [User Authentication](#user_auth)  
  2. [Product Identification](#prod_id)  

---

## Main-Processes

### i) Querying Nutrition Facts <a name="querying_nutrition_facts"/>
In this interaction, users can query Fridgy for nutrition values. As answer, the nutrition values of all products that match the initial query term are returned.

|#   | Party     | Message  |
|:---|:----------|:---------|
|01  | Customer  | “Hey, what are the nutrition values of feta?” |
|02  | Telegram  | “I have found information about the following items: Feta has 270g energy in kcal, 22.5g fat, ... ; Feta Coop has 266g energy in kcal, 22g fat, ...” |

![Flowchart_3](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/querying_nutrition_facts.png)


### ii) Ordering Food <a name="ordering_food"/>
This interaction turned out to be the most complicated one since it is not a straight-forward intent-fulfilment-pipeline. Most importantly, a product must be uniquely identified and the desired quantity must be captured before the order is registered. Once that happenend, the CIU issues a delivery and places the item into the virtual Fridgy fridge using the user's bearer token stored in the CRM.

|#   | Party     | Message  |
|:---|:----------|:---------|
|01  | Customer  | “Hey, I’d like to order Milk.” |
|02  | Telegram  | “There are several products that match your query: 1) Milk ; 2) Milk Drink (Chocolate). Which one do you mean?”  |
|03  | Customer  | _clicks on callback button_ |
|04  | Telegram  | “Thank you for your order. Your 1 Milk has been added to your fridge.”  |

![Flowchart_2](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/ordering_food.png)


### iii) Querying Fridge Inventory <a name="querying_fridge_inventory"/>
This interaction represents the simplest intent-fulfilment-pipeline since it does not include any parameters. After Dialogflow fires the fulfilment, the CIU queries the user's virtual fridge content on Fridgy using the bearer token attached to the user's customer record stored in the CRM.

|#   | Party     | Message  |
|:---|:----------|:---------|
|01  | Customer  | “Show me my fridge” |
|02  | Telegram  | “Here’s your current fridge inventory: 251g Feta Coop, ...” |

![Flowchart_1](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/querying_fridge_inventory.png)




## Sub-Processes
Sub-processes represent atomic pieces of work which start and end in the CIU lane.

### i) User Authentication <a name="user_auth"/>
When an interaction involves user specific information stored on third party systems, the CIU must be authenticated to act as this user on this system.

![Flowchart_4](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/user_authentication.png)

### ii) Product Identification <a name="prod_id"/>
When an interaction requires a distinct product intensification, the following process applies.

![Flowchart_5](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/flowcharts/product_identification.png)
