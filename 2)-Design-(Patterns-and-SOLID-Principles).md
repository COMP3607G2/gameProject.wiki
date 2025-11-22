Our group implemented three design patterns in our Jeopardy game.

Firstly, the Strategy pattern was used to segregate and distinguish the different readers and writers available in the game.

Firstly, the Template pattern was used as means of separating the different types of reading. Aligning with the Open/Closed Principle, we segregated reader classes for XML, JSON and CSV files by creating a common interface and then encapsulating each class with a similar method so they can be interchangeable with one another.