This chapter describes the fictive integration problem that we will solve in this project. People should be able to order groceries using nothing else but their speech. To allow this, we integrate three different parties.

![Central Integration Unit (CIU)](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/CIU.png)


## Grocery Store
This component is represented by [Fridgy](https://fridgy-frontend.herokuapp.com/), an online service that allows to register products by simply scanning their product code. Consequently, product can be queries in order to receive nutritional information and user can maintain their private virtual fridge. We will use this service for mainly two tasks. One is the retrieval of product information. Secondly, the virtual fridges are used to keep track of all the received goods.

## CRM
This component represents the central storage unit for all customer information. The CIU requests customer names and delivery addresses and forwards it to the logistics system when required. Furthermore, the customers API tokens are also stored in this component. Although only the Fridgy token is of relevance currently, the architecture allows to annex several tokens from different systems to a customer.

## Logistics
This component (virtually) dispatches and sends the ordered goods. The delivery address is provided from the CIU. Auxiliary customer information as well as token information will never be sent to the logistics component.

## Telegram Bot
The communication with the CIU takes place exclusively by means of a Telegram bot. When a user starts this bot, two things happen immediately. First, the user's Telegram ID will be stored in the CRM component. Second, a Fridgy account with one virtual fridge will be created and an unlimited bearer token for this account is stored in the CRM.

## Text Recognition
To facilitate the automated interaction between Telegram bot and user, [Dialogflow](https://dialogflow.com/) is used. This Google service allows to set up intent-fulfillment-pipelines which are generically trained using some sample chat interaction.
