## **DESIGN PATTERNS:**

Our group implemented three design patterns in our Jeopardy game.

Firstly, the Observer pattern was used to simulate how different displays for each player would show for them. The message would show the current player’s score when it was updated.

Secondly, the Strategy pattern was used as means of separating the different types of readers. Aligning with the Open/Closed Principle, we segregated reader classes for XML, JSON and CSV files by creating a common interface and then encapsulating each class with a similar method so they can be interchangeable with one another.

Thirdly, the Composite pattern was used to display the different categories available to the players. Each Question was a leaf and a Category would consist of related Question components.

## **SOLID PRINCIPLES:**
