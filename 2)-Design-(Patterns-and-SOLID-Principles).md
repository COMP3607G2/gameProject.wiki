# **DESIGN PATTERNS**
Our group implemented three design patterns in our Jeopardy game.

Firstly, the Observer pattern was used to simulate how different displays for each player would show for them. The message would show the current player’s score when it was updated.

Secondly, the Strategy pattern was used as means of separating the different types of readers. Aligning with the Open/Closed Principle, we segregated reader classes for XML, JSON and CSV files by creating a common interface and then encapsulating each class with a similar method so they can be interchangeable with one another.

Thirdly, the Composite pattern was used to display the different categories available to the players. Each Question was a leaf and a Category would consist of related Question components. It was used to identify if all questions are answered in a particular category, so players would be aware which categories not to choose from.

# **SOLID PRINCIPLES**
The first SOLID principle is Single Responsibility. This ensures each class has one responsibility, to prevent any coupling that would make changes to the respective classes easier and would make code much easier to maintain, debug and maintain. In the game, the Reader classes have the responsibility of reading the respective files and the Writer classes have the responsibility of writing to the respective files.

The second SOLID principle is Open/Closed. This allows software entities to be open for extension but closed for extension, meaning classes use interfaces to implement loose coupling so changes in one class does not result in changes for related classes. In the game, the CSVReader, JSONReader and XMLReader classes used a similar interface, Reader, so they can implement a similar read method yet still being able to modify it according to each file type. The same was done for TXTWriter, DOCWriter and PDFWriter classes that implemented a Writer interface with a common write method.

The third SOLID principle is Liskov Substitution. This enforces that super classes can be replaceable by its subclasses without breaking the application, by using a shared interface. In the game, both Reader and Writer interfaces are used so each can be substituted with the respective subclasses and interchangeable.

The fourth SOLID principle is Interface Segregation. This states that classes should not depend on interfaces that they do not depend on. In the game, both Reader and Writer subclasses have to depend on their interfaces in order to carry out their operations.

The fifth SOLID principle is Dependency Inversion. This consists of two rules whereby high-level modules should not depend on low-level modules but on abstractions and abstractions should not depend on details, but details should depend on abstractions. If Open/Closed and Liskov Substitution principles are followed, it would satisfy Dependency Inversion. We see with each of the Reader and Writer subclasses, they use a static class using the interface and for the dynamic types, they implement the respective subclass. When this is done, it allows for different classes to implement the interfaces in the future without affecting the application as well as it does not break the application.
