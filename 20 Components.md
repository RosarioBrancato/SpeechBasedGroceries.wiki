This chapter describes the fictive integration problem that we will solve in this project. People should be able to order groceries using nothing else but their speech. To allow this, we integrate three different parties.

![Central Integration Unit (CIU)](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/CIU.png)


## Grocery Store

This component is represented by Fridgy, an online service that allows to register products by simply scanning their product code. Consequently, product can be queries in order to receive nutritional information and user can maintain their private virtual fridge. We will use this service for mainly two tasks. One is the retrieval of product information. Secondly, the virtual fridges are used to keep track of all the received goods.


## Speech Recognition
This component is represented by Dialogflow. This Google service facilitates the setup and testing of both textual and spoken interaction with a software. In a first step, we will focus on the textual functionalities (i. e. chat bot) since it does not require any additional hardware. The goal is to implement simple statements such as:

* requesting current fridge inventory
* ordering products
* consume products
* rash products 
 

## Payment Processor
This component is represented by a Google Sheet file. Each order triggers an accounting record which indicates the user, the grocery store, and the payment value. Once a certain total value is reached, this service issues a debit transaction.

## CRM
This component represents the central storage unit for all customer information. Client names and delivery addresses are populated to the dispatching system when needed. This architecture ensures the atomic storage of customer information which reduces the risk of having duplicate data.

## Logistics
This component virtually dispatches and sends the goods ordered to a client’s address. It may keep track of partial deliveries and processes returns.

