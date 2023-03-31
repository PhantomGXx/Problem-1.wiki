___Welcome to the Problem-1 Github Wiki!___

_Written by ASN (401104179)_

# The main class 'Building' and its Subclasses
## Introduction
This repository contains a Python class for buildings and an inherited class for apartments, offices, restaurants, malls, banks, theaters, churches, mosques, shops, warehouses, parking lots, parks, libraries, and town halls, each with their own set of functionalities. The purpose of these classes is to provide a framework for managing different types of building properties and their unique features, including specific attributes and methods.

### Building Class
The Building class has six main attributes defined in its constructor: **Name**, **Building**, **Owner**, **Usage**, **Address**, **Age**, and **Worth**. Name, Building, Owner, and Address are _strings_, while Age and Worth are _integers_. The class has four instance methods:

•	Description(): returns a string that describes the Building's attributes.

•	Enter(x): returns a message when someone enters the building.

•	Exit(x): returns a message when someone exits the building.

•	Sell(x) and Buy(x): return messages when the Building is bought or sold.

### _For example:_ Apartment
The Apartment class is derived from the Building class and inherits all its attributes and methods. Additionally, the Apartment class has several new attributes defined in its constructor: 

•	_NumberOfLevels_

•	_NumberOfApartments_

•	_NumberOfResidents_

•	_CaretakerName_

•	_MonthlyPayment_

This class defines several instance methods that simulate activities that might occur in an apartment building, such as:

•	Payment(x): Simulates a resident making their monthly rent payment.

•	Advertisement(): Returns a message advertising the apartment building to potential renters.

•	CallCaretaker(x): Simulates a resident calling the building caretaker.

•	Sleep(x): Simulates a resident going to sleep in their apartment.

•	Partying(x): Simulates a resident throwing a party in their apartment.

•	Report(x): Simulates a resident reporting noise from another apartment.

### Conclusion
This code example demonstrates how inheritance can be used to create subclasses that inherit attributes and methods from a parent class. By defining a parent class with common attributes and methods, we can create derived classes that add new attributes and methods while maintaining the properties of the parent class. In this case, the Building class is the base class that defines common attributes and methods used by buildings, and in our example, the Apartment class is a derived class that adds new attributes and methods specific to apartments.

Class Diagram: 
![ClassDiagramProblem1-Picture](https://user-images.githubusercontent.com/126481191/229209768-dbebab26-611a-4c9a-bb1d-726f87502821.png)


