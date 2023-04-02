___Welcome to the Problem-1 Github Wiki!___

_Written by ASN (401104179)_

# The main class 'Building' and its Subclasses
## Introduction
This repository contains a Python class for buildings and classes derived from it for apartments, offices, restaurants, malls, banks, theaters, churches, mosques, shops, warehouses, parking lots, parks, libraries, and town halls, each with their own set of methods. The purpose of these classes is to provide a framework for managing different types of building properties and their unique features, including specific attributes and methods.


***

### Building Class
The Building class, which is our **main** class, has six main attributes defined in its constructor: **Name**, **Building**, **Owner**, **Usage**, **Address**, **Age**, and **Worth**. Name, Building, Owner, and Address are _strings_, while Age and Worth are _integers_. The class has four instance methods:

* Description(): returns a string that describes the Building's attributes.

`return f"{self.Name} {self.Building} is owned by {self.Owner} and used as a(n) {self.Usage} building by the address {self._Address}, built {self.Age} years ago and worth {self.Worth} dollars."`

* Enter(x): Returns a message when someone enters the building.

* Exit(x): Returns a message when someone exits the building.

* Sell(x) and Buy(x): Return messages when the Building is bought or sold.



***


### **Inheritance Example:** Apartment( )
The Apartment class is derived from the Building class and inherits all its attributes and methods. Additionally, the Apartment class has several new attributes defined in its constructor: 

* _NumberOfLevels_

* _NumberOfApartments_

* _NumberOfResidents_

* _CaretakerName_

* _MonthlyPayment_


This class defines several instance methods that simulate activities that might occur in an apartment building, such as:

* Payment(x): Simulates a resident making their monthly rent payment.

* Advertisement(): Returns a message advertising the apartment building to potential renters.

`return f"{self.Name} {self.Building} has {self.NumberOfLevels} levels with {self.NumberOfApartments} homes inside. Each home is worth {(self.Worth / self.NumberOfApartments)} dollars. Join the neighborhood today!"`

* CallCaretaker(x): Simulates a resident calling the building caretaker.

* Sleep(x): Simulates a resident going to sleep in their apartment.

* Partying(x): Simulates a resident throwing a party in their apartment.

* Report(x): Simulates a resident reporting noise from another apartment.


***


### **Encapsulation Example:** Bank( )
The Bank class is derived from the Building class and inherits all its attributes and methods. Additionally, like the Apartment class, the Bank class has several new attributes defined in its constructor: 

*	_NumberOfSafes_ (Private Member)

* 	_NumberOfEmployees_ 

*	_NumberOfGuards_

Encapsulation is a concept in object-oriented programming that involves protecting the data within an object by controlling access to it. In the Bank class, we can use encapsulation to protect the "NumberOfSafes" attribute, which is a sensitive piece of data that we don't want to be modified or accessed directly from outside the class. To achieve this, we can make "NumberOfSafes" a private member of the class by adding double underscores before the variable name, as shown below:

`self.__NumberOfSafes`

This class also defines several instance methods that simulate activities that might occur in a Bank building, such as:

* Deposit(x,y): Simulates a customer depositing an amount of money into their bank account.

* Withdraw(x,y): Simulates a customer withdrawing an amount of money from their bank account.

* Transfer(x,y,z): Simulates a customer transferring an amount of money from their bank account into another.

* Security(): A simple evaluation of the amount of security the bank has by doing this comparison.

`if int(self.NumberOfGuards) >= int(self.__NumberOfSafes / 5):`

`       return f"{self.Name} {self.Building} has a reasonable amount of Security."`

`else:`

`       return f"{self.Name} {self.Building} does not have a reasonable amount of Security."`

***


### **Composition Example:** BuildingList[ ]
As a means of creating a relationship between the objects made from each class, we made it so that each new object created is added to a list by the name of 'Building List'. And each item is composed of _"self.Name" + "self.Building"_, like this:

`BuildingList.append(f"{self.Name} {self.Building}")`

With this, we can now see all the created objects listed together to be called for more easily.

***

### **Aggregation Example:** Warehouse( )
The Warehouse class is derived from the Building class and inherits all its attributes and methods. Additionally, like the previous classes, the Warehouse class has several new attributes defined in its constructor: 

*	_NumberOfStorages_ 

* 	_NumberOfEmployees_ 

*	_NumberOfGuards_

It also includes a list called "Storage" that allows us to add things to a storage list. This list is not specific to each instance of the class, but instead is a global list that all instances share. This is an example of aggregation, where objects of one class (in this case, the Warehouse class) contain objects of another class (in this case, the list "Storage").

`    global Storage`

`    Storage = [ 'Other Items' ]` <- Aggregation

This class defines several instance methods that simulate activities that might occur in a Warehouse building, such as:

* StoreItem(x,y): Simulates a customer storing an item in their storage.

`    def StoreItem(self,x='An item',y='a Client'):`

`        if x != 'An item':`

`            Storage.append(x)` 

`        return f"{x} was stored inside {y}s Storage Unit in {self.Name} {self.Building}."`

* CollectItem(x,y): Simulates a customer collecting an item from their storage.

`    def CollectItem(self,x='An item',y='a Client'):`

`        if x != 'An item':`

`            if Storage.count(x) > 0:`

`                Storage.remove(x)`

`        return f"{x} was collected from {y}s Storage Unit in {self.Name} {self.Building}."`

* Security(): A simple evaluation of the amount of security the bank has by doing this comparison.

`if int(self.NumberOfGuards) >= int(self.__NumberOfStorages / 6):`

`       return f"{self.Name} {self.Building} has a reasonable amount of Security."`

`else:`

`       return f"{self.Name} {self.Building} does not have a reasonable amount of Security."`

***

### Conclusion
This code example demonstrates how inheritance, encapsulation, composition, and aggregation can be used to create subclasses that **inherit **attributes and methods from a parent class, **protect** special attributes, **store data** for their own class and are able to have it **printed** later. For Inheritance, By defining a parent class with common attributes and methods, we can create derived classes that add new attributes and methods while maintaining the properties of the parent class. For Encapsulation, we define the Bank class that includes sensitive data, which is 'NumberOfSafes' which should not be easily accessible outside of the class. For Composition, we create a global list called 'BuildingList' which is shared by all the objects and add the Name and Building of each defined object. For Aggregation, the Warehouse class demonstrates it by containing a global list object (Storage), which is shared across all instances of the class.

Class Diagram: 
![ClassDiagramProblem1-Picture](https://user-images.githubusercontent.com/126481191/229278877-c529cdd3-914a-4759-815a-2172f9d4a7b8.png)



