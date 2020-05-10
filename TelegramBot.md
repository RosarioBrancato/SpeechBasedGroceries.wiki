User can communication with the CIU by means of a Telegram bot called [@SpeechBasedGroceries](https://telegram.me/speechbasedgroceries). When a user starts this bot, two things happen immediately. First, the user's Telegram ID will be stored in the CRM component. Second, a Fridgy account with one virtual fridge will be created and an unlimited bearer token for this account is attached to the customer record in the CRM.

![telbot01](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/telbot01.png)

Nutrition values can be queries with "Show me the nutrition values of ...". Technically, this interaction does not require any authentication since it does not access information of an account's virtual fridge. The returned nutrition facts have public character and could also be looked up without having a Fridgy account. As can be seen below, nutrition facts of three different products are returned, since all their product names match with the initial query _Feta_.

![telbot02](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/telbot02.png)

With the wording "Order ...", groceries can be ordered. It must be mentioned, that the clash of English texting language and German product names may cause some issues regarding the proper product identification. Other than in the case of asking for nutrition facts, an ordered product must be distinctively identified. Therefore [callback buttons](https://core.telegram.org/bots#inline-keyboards-and-on-the-fly-updating) are used which ensure that the user confirms the desired product.

![telbot03](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/telbot03.png)

After the product is ordered, it is already placed into the virtual fridge.

![telbot04](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/telbot04.png)
