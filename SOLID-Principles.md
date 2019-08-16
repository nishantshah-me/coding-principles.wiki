* **S is the Single Responsibility Principle (SRP)**
A class or a method should only contain implementational code which solves a single purpose. This makes code easy to test and debug. It also gives an advantage of making the system loosely designed.
Violations of the SRP could be the class seems to be doing too much work, is too big and too complicated. 
The way to fix this is to split the class into multiple responsibilities.
* **O is the Open-Closed Principle (OCP)**
The classes should be "open for extension but closed for modification". This can be achieved by using concepts of inheritance (or extend) the behavior of a class, without modifying the class itself.
Following the OCP should make the behavior easier to change and help us avoid breaking existing behavior while making changes.
Violations of the OCP could be a similar area of code being modified multiple times. Another potential area is switch-case statements where constantly types are added.
* **L is the Liskov Substitution Principle (LSP)**
Child class should not break the parent class’s type definition and behavior. Thus when required parent class should be substituted by child class without breaking the functionality.
* **I is Interface Segregation Principle (ISP)**
Separate interfaces according to their functional areas or purposes, as done in SRP.SRP is applied to classes and methods, ISP applies to interfaces.
This again helps in achieving a loosely coupled system which is always open for extension.
Violations: When some component of a Base Interface is not being used by all of its child interfaces, then it is likely to revisit the Interface design.
* **D is a Dependency Inversion Principle (DIP)**
This principle primarily focuses on the use of Dependency Injection (DI) and implementation of the Interfaces.
If a class depends on another class, then we need to change one class if something changes in the dependent class. 
This can be fixed by creating Interfaces of dependent class, thus binding the interface through DI.
