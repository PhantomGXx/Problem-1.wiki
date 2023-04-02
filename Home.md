___Welcome to the Problem-1 Github Wiki!___

_Written by ASN (401104179)_

# The main class 'Building' and its Subclasses
## Introduction
This repository contains a Python class for buildings and an inherited class for apartments, offices, restaurants, malls, banks, theaters, churches, mosques, shops, warehouses, parking lots, parks, libraries, and town halls, each with their own set of functionalities. The purpose of these classes is to provide a framework for managing different types of building properties and their unique features, including specific attributes and methods.


***

### Building Class
The Building class has six main attributes defined in its constructor: **Name**, **Building**, **Owner**, **Usage**, **Address**, **Age**, and **Worth**. Name, Building, Owner, and Address are _strings_, while Age and Worth are _integers_. The class has four instance methods:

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

 `self.__NumberOfSafes`

* 	_NumberOfEmployees_ 

*	_NumberOfGuards_


This class defines several instance methods that simulate activities that might occur in an apartment building, such as:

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

### Conclusion
This code example demonstrates how inheritance can be used to create subclasses that inherit attributes and methods from a parent class. By defining a parent class with common attributes and methods, we can create derived classes that add new attributes and methods while maintaining the properties of the parent class. In this case, the Building class is the base class that defines common attributes and methods used by buildings, and in our example, the Apartment class is a derived class that adds new attributes and methods specific to apartments.

Class Diagram: 
![ClassDiagramProblem1-Picture](https://user-images.githubusercontent.com/126481191/229278877-c529cdd3-914a-4759-815a-2172f9d4a7b8.png)



