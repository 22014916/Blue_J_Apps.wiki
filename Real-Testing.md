# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Requirements
### Feature Stage 1 - User Output   
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you).  It should look something like what is shown below   

![Program Heading](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/ProgramHeading.jpg)   
Most methods accesses by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the use that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.
### Features Stage 2 - User Menu
The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** a new Product to stock list
2. **Print** all the products in stock
3. **Quit** the application
### Features Stage 3 - Additional Features
Once the basic menu is working then extend the menu to offer the following additional features.  You may want to use the **StockDemo** class to add more products to the stock to make testing easier.
1. **Remove** a product from stock list
2. **Deliver** a quantity of product
3. **Sell** a quantity of product
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low
7. **Re-Stock** Re-stock all the low stock items up to a set minimum level
8. **Quit** the application
## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)
I have investigated the different Java IDEs (Integrated Development Environments) as some of them support UML, and in particular JDeveloper by Oracle can be used to easily create a full class diagram (see below).  JDeveloper also can create use case, sequence and activity diagrams.  It is also free.

[Best Java IDEs for 2020](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs)   

#### BlueJ Extensions
Please watch this short video (10 mins) on how to extend BlueJ so that it can produce a more detailed Class diagram, however it is difficult to product and has no ability to show the relationships between the classes.  The multi-project workspace extension, is in my view worth installing and I use it all the time.  Similarly adding getter/setters automatically is worth using.    
[Installing BlueJ Extensions Video](https://www.youtube.com/watch?v=x3p01Eh-kTY&feature=youtu.be&ab_channel=DerekPeacock)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/22014916/Blue_J_Apps/blob/master/images/UML%20Diagram.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Nokia Brick" | Product added | Product added | |
| 02 | Add Product | id = 112,<br/> Name = "Iphone X" | Product added | Product added | |
| 03 | Add Product | id = 113,<br/> Name = "Samsung galaxy s11" | Product added | Product added | |
| 04 | Add Product | id = 114,<br/> Name = "Samsung Galaxy S9" | Product added |Product added  | |
| 05 | Add Product | id = 115,<br/> Name = "Nokia Lumia" | Product added | Product added | |
| 06 | Add Product<br/>(duplicate ID) | id = 111,<br/> name = "Nokia Brick" | Error Message |  |  |
| 07 | Add Product<br/>(Nokia Brick) | <br/> name = "" | Product added |  | |
| 08 | Remove Product | id = 1| Product removed | Nokia Brick stock level: has been removed | |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | Product ID 203 Not found | |
| 10 | Print All Products | Print Chosen | all products listed |  | |
| 11 | Deliver Product | id = 1,<br/> amount = 1 | quantity = 1 | Product delivered | |
| 12 | Deliver Product<br/>(-ve amount) | id = 555,<br/>amount = 555 | Error Message |  | |
| 13 | Sell Product | id = 2,<br/> amount = 3 | quantity = 3 |  | |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 |  | |   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message |  | |   
| 16 | Search Product | ID = 2 | 1 Product Listed | Iphone X | |
| 17 | Low Stock | amount = 0  | All  Products Listed that are low | Attempt to sell an out of stock item | |

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt]()   
[Tests 8 to 17.txt]()   

## Evaluation (10  Marks)
* Stock manager provide access to the Stock ArrayList

Evaluation
- I believe that the app is not that versatile for users to use and would recommend if there were was the ability for the user 
  to enlist new products themselves instead of working with already added products.
- The program doesn't have enough functions to be able to satisfy user needs.
- Sell option should have both the name and id option in case of duplicate names of certain products.
- Blue Jay is a very buggy app and the user interface is not very good and user-friendly
- BlueJay doesn't offer a versatile code menu and the tools are very hard to use when doing Java OOP and can have problems with refractoring.

