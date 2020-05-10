This chapter describes the fictive integration problem that we will solve in this project. People should be able to order groceries using their natural language. To allow this, we integrate five different parties.

![Central Integration Unit (CIU)](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/CIU.png)


## Grocery Store
This component is represented by [Fridgy](https://fridgy-frontend.herokuapp.com/), an online service that allows to register products by simply scanning their product code. Consequently, product can be queries in order to receive nutritional information and user can maintain their private virtual fridge. We will use this service for mainly two tasks. One is the retrieval of product information. Secondly, the virtual fridges are used to keep track of all the received goods.

## CRM
This component represents the central storage unit for all customer information. The CIU requests customer names and delivery addresses and forwards it to the logistics system when required. Furthermore, the customers API tokens are also stored in this component. Although only the Fridgy token is of relevance currently, the architecture allows to annex several tokens to a customer from different systems.

## Logistics
This component (virtually) dispatches and sends the ordered goods. The delivery address is provided from the CIU. Auxiliary customer information as well as token information will never be sent to the logistics component as there is no need for it. One delivery can have several positions.

## Bank
This component has no real foundation yet but rather act as a placeholder for a later implementation. The idea is, to let the CIU check a customer's credit before issuing a delivery. At the moment every customer will have enough credit which allows unlimited grocery shopping - lovely, right?

## Text Recognition
As the name of this project suggests, groceries are managed using natural language. The Google service [Dialogflow](https://dialogflow.com/) allows to set up intent-fulfilment-pipelines which are generically trained using some sample sentences. Once an intent is detected, the relating fulfilment is triggered which calls appropriate function(s) in our CIU. A [Telegram Bot](https://github.com/RosarioBrancato/SpeechBasedGroceries/wiki/TelegramBot) facilitates the interaction with Dialogflow and extends the user base easily.
