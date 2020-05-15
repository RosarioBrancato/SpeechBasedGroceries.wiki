As one can see from the below illustration CIU represents the central unit that coordinates the communication between the other systems. It is therefore crucial that there are well defined **interfaces** between CIU and the respective system.

![introduction](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/introduction.png)

### Clients
Since we decided to program all the integration ourselves within a .NET project in C# we developed our own clients. A client is a class that defines all the **interactions** between the CIU and the external system. Certain resources (e.g. customers) have an individual data model and representation in each system. It is the responsibility of the respective client-interface to provide a mapping between the inside and outside world. This architecture decision allows to separate system specific code in the clients and keep the CIU clean and simple. All the conversion of data model and communication to the systems is delegated to the clients. This also prevents that any external changes can break any logic within the CIU. If changes happen, only the respective client must be updated to ensure the system's integrity.

![introduction](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/client_architecture.png)

The following sections give a better overview of how such a client is implemented. We can distinguish two main types of clients: **API**- and **SQL**-Clients. While the Grocery Store represented by Fridgy is communicated with over API, CRM and Logistics both are SQL databases. The Bank component is currently implemented as a placeholder. The client is already written but does not communicate to an outside system yet. It only provides certain dummy functionalities that can later be replaced by a real functions.

## FridgyClient
Fridgy is a fridge-tracking application that does allow a user to scan products and add them to their fridge. All major functions are available over a [RESTful API](http://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm). The full description of all features can be found in the [Swagger documentation](https://app.swaggerhub.com/apis-docs/TKone7/fridgy/1.0.0#/).

### Client code from swagger-file
A very simple way to interact with a _well-documented_ API is to use the documentation to create client code in the desired programming language. Swagger itself provides this functionality via ["Swagger Codegen"](https://swagger.io/tools/swagger-codegen/). However, we used `autorest`, a similar toolkit provided by [Azure](https://github.com/Azure/autorest).

This simple command is enough to create the C# client based on the input swagger file `TKone7-fridgy-1.0.0-swagger.yaml`.

```bash
autorest --input-file=TKone7-fridgy-1.0.0-swagger.yaml --v3 --csharp --output-folder=FridgySwagger --namespace=SpeechBasedGroceries.Parties.Fridgy.Client --add-credentials
```
Not only does this code handle all the HTTP requests, header and authentication, but it also provides all the necessary objects that need to be provided to the API in a JSON format.

### Mapping
Although the generated code provides us already with all the models that are required by the API we need to convert those into internal representations. The example below shows how the `MapProduct` function converts a product returned by the generated client of type `SpeechBasedGroceries.Parties.Fridgy.Client.Models.Product` into a CIU internal representation of the product `DTOs.Product`.

```csharp
public DTOs.Product GetProductByBarcode(string barcode)
{
	// this function returns the CIU-conform Product object
	Product product = client.Get.Barcode(barcode);
	return MapProduct(product);
}
```

### Authentication
Certain actions can be performed without authenticating against the API, like retrieving product information. As soon as one starts to use the features of keeping track of a fridge he or she needs an account to access his fridge.

When a user interacts the first time with our chatbot we automatically create a new user account in Fridgy. The returned Javascript Web-Token (JWT) is then stored into the CRM. When a returning user later wants to check the content of its fridge the token is first retrieved from the CRM and then added to the header of all requests sent to Fridgy.

Let's see this behaviour in the following case, where the user checks his fridge inventory:

```csharp {.line-numbers}
public Inventory GetFridgeInventory()
{
	Inventory inventory = null;

	if (this.CurrentCustomer != null)
	{
		Token token = this.CurrentCustomer.GetFridigyToken();
		if (token != null && !string.IsNullOrWhiteSpace(token.Value))
		{
			this.FridgyClient.SetToken(token.Value);
			inventory = this.FridgyClient.GetFridgeInventory();
		}
	}

	return inventory;
}
```


## CrmClient
Microsoft SQL Server DB on Azure


## LogisticsClient
Microsoft SQL Server DB on Azure


## BankClient
Random
