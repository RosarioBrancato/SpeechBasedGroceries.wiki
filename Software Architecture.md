The CIU represents the central unit that coordinates the communication between the other systems. It is therefore crucial that there are well defined **interfaces** between CIU and the respective system. The technical architecture design as suggested by [Rosario](https://github.com/RosarioBrancato) is shown below.

![CIUdiagram](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/CIUdiagram.png)

## Dialogflow
The CIU has a Dialogflow webhook to process requests and return responses. In our project Dialogflow is integrated in the Telegram bot [@SpeechBasedGroceries](https://telegram.me/speechbasedgroceries). The user interacts with Dialogflow through the Telegram bot. The intent of the user is recognised by Dialogflow and once all the required information to fulfil the intent is gathered, Dialogflow sends a request to the CIU. The CIU will process the corresponding business logic to fulfil the user's request and a response is sent back to Dialogflow, which is then also forwarded to Telegram.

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
Similarly, CIU internal objects need to be converted when the client needs to transmit them to the API. In this case below we see how an internal `DTOs.Product` is being added to the fridge.
```csharp
public string PutItemInFridge(DTOs.Product product)
{
	Item newitem = new Item();
	Fridge fridge = this.GetFridges().FirstOrDefault();
	if (fridge != null)
	{
		BaseItem item = new BaseItem(); //(1)
		item.Barcode = product.Barcode;
		item.Qty = 1;
		newitem = client.Add.FridgeMethod(item, fridge.Id.ToString());
	}
	return newitem.Id.ToString();
}
```
From the [documentation](https://app.swaggerhub.com/apis-docs/TKone7/fridgy/1.0.0#/items/add_item_to_fridge) we learn that the `POST` method on the endpoint `/fridges/{uuid}/items` requires an JSON object in the form:
```json
{
  "barcode": "string",
  "expiry": "2020-05-15",
  "qty": 0
}
```
This is represented by the `SpeechBasedGroceries.Parties.Fridgy.Client.Models.BaseItem` which is created in the above code `(1)` and subsequently filled with information from the local product object. The `BaseItem` is then sent over the API and the UUID of the new resource is returned.

### Authentication
Certain actions can be performed without authenticating against the API, like retrieving product information. As soon as one starts to use the features of keeping track of a fridge he or she needs an account to access his fridge.

When a user interacts the first time with our chatbot we automatically create a new user account in Fridgy. The returned Javascript Web-Token (JWT) is then stored into the CRM. When a returning user later wants to check the content of its fridge the token is first retrieved from the CRM and then added to the header of all requests sent to Fridgy.

Let's see this behaviour in the following case, where the user checks his fridge inventory:

```csharp
public Inventory GetFridgeInventory()
{
	Inventory inventory = null;

	if (this.CurrentCustomer != null)
	{
		Token token = this.CurrentCustomer.GetFridigyToken(); //(1)
		if (token != null && !string.IsNullOrWhiteSpace(token.Value))
		{
			this.FridgyClient.SetToken(token.Value); //(2)
			inventory = this.FridgyClient.GetFridgeInventory(); //(3)
		}
	}

	return inventory;
}
```
During a previous registration call the `CurrentCustomer` object is populated with the user talking with the chatbot. In step `(1)` the token is retrieved through the CRM client and passed on to the FridgyClinent `(2)`. Eventually, the FridgyClient is used to query the inventory `(3)`.


## CrmClient
The second type of clients handle communication with the Microsoft SQL Servers on Azure. The database structure is rather simple as can be seen in the ERD below.

![CrmClientSQL](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/CrmClientSQL.png)


`CrmDAO` provides all the necessary functions to facilitate **CRUD** operations on both **customer** and **token** objects. But it is not called directly by the business logic but only through the `CrmClient`
```csharp
// List of all public functions
public CrmClient(){}
public Customer GetCustomerById(string id){}
public Customer GetCustomerById(int id){}
public Customer GetCustomerByTelegramId(int telegramId){}
public Customer CreateUpdateCustomer(Customer customer, bool includeTokens = false){}
public bool DeleteCustomer(Customer customer){}
public Token CreateUpdateToken(Token token){}
public bool DeleteToken(Token token){}
public bool IsValidId(string id){}
public bool IsValidTelegramId(int id){}
```

When reading from the token- or customer-tables it is the responsibility of the `CrmDAO` to return valid CIU objects to the integration engine. The internal (private) mapping functions to this:
```csharp
private Customer MappingCustomer(SqlDataReader dr)
{
	Customer customer = new Customer()
	{
		Id = Int32.Parse(dr["f_cus_id"].ToString()),
		Firstname = dr.IsDBNull("f_cus_firstname") ? default : dr["f_cus_firstname"].ToString(),
		Surname = dr.IsDBNull("f_cus_surname") ? default : dr["f_cus_surname"].ToString(),
		Birthdate = dr.IsDBNull("f_cus_birthdate") ? default : DateTime.Parse(dr["f_cus_birthdate"].ToString()),
		Street = dr.IsDBNull("f_cus_street") ? default : dr["f_cus_street"].ToString(),
		Zip = dr.IsDBNull("f_cus_zip") ? default : dr["f_cus_zip"].ToString(),
		City = dr.IsDBNull("f_cus_city") ? default : dr["f_cus_city"].ToString(),
		Country = dr.IsDBNull("f_cus_country") ? default : dr["f_cus_country"].ToString(),
		Email = dr.IsDBNull("f_cus_email") ? default : dr["f_cus_email"].ToString(),
		TelegramId = dr.IsDBNull("f_cus_telegramid") ? default : Int32.Parse(dr["f_cus_telegramid"].ToString().Trim())
	};

	customer.Tokens = GetTokens(customer.Id);

	return customer;
}
```
The reverse of this happens when `CRMDao` needs to create a record in the database based on a customer object (`SpeechBasedGroceries.DTOs.Customer`).

```csharp
public Customer CreateCustomer(Customer customer)
{
	string sql = "INSERT INTO [dbo].[t_customer] "
			   + "  (f_cus_firstname, f_cus_surname, f_cus_birthdate, "
			   + "   f_cus_street, f_cus_zip, c.f_cus_city, f_cus_country, "
			   + "   f_cus_email, f_cus_telegramid) "
			   + "VALUES "
			   + "  ((@p1), (@p2), (@p3), "
			   + "   (@p4), (@p5), (@p6), (@p7), "
			   + "   (@p8), (@p9)) "
			   + "SELECT SCOPE_IDENTITY()";

	Customer _customer = null;

	using (SqlConnection connection = this.getConnection())
	{
		connection.Open();
		using (SqlCommand cmd = new SqlCommand(sql, connection))
		{
			cmd.Parameters.AddWithValue("@p1", (customer.Firstname is null) ? (object)DBNull.Value : customer.Firstname);
			cmd.Parameters.AddWithValue("@p2", (customer.Surname is null) ? (object)DBNull.Value : customer.Surname);
			cmd.Parameters.AddWithValue("@p3", (customer.Birthdate is null) ? (object)DBNull.Value : customer.Birthdate);
			cmd.Parameters.AddWithValue("@p4", (customer.Street is null) ? (object)DBNull.Value : customer.Street);
			cmd.Parameters.AddWithValue("@p5", (customer.Zip is null) ? (object)DBNull.Value : customer.Zip);
			cmd.Parameters.AddWithValue("@p6", (customer.City is null) ? (object)DBNull.Value : customer.City);
			cmd.Parameters.AddWithValue("@p7", (customer.Country is null) ? (object)DBNull.Value : customer.Country);
			cmd.Parameters.AddWithValue("@p8", (customer.Email is null) ? (object)DBNull.Value : customer.Email);
			cmd.Parameters.AddWithValue("@p9", customer.TelegramId);

			int customerId = 0;
			try
			{
				customerId = Int32.Parse(cmd.ExecuteScalar().ToString());
				customer.Id = customerId;
				_customer = customer;
			}
			catch (Exception e)
			{
				Console.Write(e.StackTrace);
			}
		}
	}

	return _customer;
}
```

### Credentials
Since the connection string should not be part of the code base we used `appsettings.json` to provide the SQL credentials. The class `AppSettings` is a singleton and provides exactly one instance all over the place. When this object is initialized from the JSON file it a `CrmDb` object that can then be used within `CrmDAO` (**D**ata **A**ccess **O**bject).


## LogisticsClient
Similar to the CrmClient, this client also represents a Microsoft SQL Servers on Azure. The ERD below shows its structure.

![LogisticsClientSQL](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/LogisticsClientSQL.png)

The LogisticsClient works in the same fashion as the CrmClient and receives its connection string from the same `AppSettings` instance. It provides the CIU with the following public functions:

```csharp
public LogisticsClient(){}
public Delivery GetDeliveryById(string deliveryId){}
public List<Delivery> GetDeliveriesByCustomerId(string customerId){}
public Delivery CreateUpdateDelivery(Delivery delivery, bool includePositions = false){}
public Position CreateUpdatePosition(Position position){}
public bool IsValidCustomerNo(string customerId){}
public bool IsValidDeliveryId(string deliveryId){}
public bool IsValidDate(string date){}
```

## BankClient
At the moment we do not have a running instance of a bank system. However, to later easily extend it we already placed the functionalities in our business logic and prepared the respective client. The client provides the following functions:
```csharp
public List<Transaction> GetTransactionsByCustomer(int customerId){}
public bool IssuePayment(int customerId, Transaction t){}
public Transaction GetRandomTransaction(bool positive = false, int amount = 0){}
```

If later a bank system is integrated the `IssuePayment` function should return a boolean value to tell the CIU if the customer has enough funds or not.
