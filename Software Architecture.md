## CIU Architecture
As one can see from the below illustration CIU represents the central unit that coordinates the communication between the other systems. It is therefore crucial that there are well defined **interfaces** between CIU and the respective system.

![introduction](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/introduction.png)

### Clients
Since we decided to program all the integration ourselves within a .NET project in C# we developed our own clients. A client is a class that defines all the **interactions** between the CIU and the external system. Certain resources (e.g. customers) have an individual data model and representation in each system. It is the responsibility of the respective client-interface to provide a mapping between the inside and outside world. This architecture decision allows to separate system specific code in the clients and keep the CIU clean and simple. All the conversion of data model and communication to the systems is delegated to the clients. This also prevents that any external changes can break any logic within the CIU. If changes happen, only the respective client must be updated to ensure the system's integrity.

![introduction](https://github.com/RosarioBrancato/SpeechBasedGroceries/blob/master/Documentation/Figures/client_architecture.png)

The following sections give a better overview of how such a client is implemented. We can distinguish two main types of clients: API- and SQL-Clients. While the Grocery Store represented by Fridgy is communicated with over API, CRM and Logistics both are SQL

## FridgyClient
API
.. also reference to [Swagger documentation](https://app.swaggerhub.com/apis-docs/TKone7/fridgy/1.0.0#/)

## CrmClient
Microsoft SQL Server DB on Azure


## LogisticsClient
Microsoft SQL Server DB on Azure


## BankClient
Random
