# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Student | The one borrowing the equipment | It stores the student's information and keeps track of the equipment they borrow. |
| Staff | The one to permit the borrowing of the equipment | It ensures that borrowing requests are reviewed and approved by authorized personnel. |
| Equipment | Available Equipment for borrowing | It stores equipment details, tracks its availability, and helps manage borrowed and returned items. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Student - Equipment | The student will borrow the equipment |
| Student - Staff | The Student will return the equipment to the staff |
| Staff - Equipment | the staff will claim the equipment and track them |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

The three classes work together to manage the borrowing and returning of sports equipment. The Student class handles the students who request to borrow equipment, while the Staff class manages and approves the requests and monitors the equipment. The Equipment class stores information about each sports item, including its availability, quantity, and condition. Through these relationships, the system makes it easier to track borrowed and returned equipment, check availability, and manage borrowing schedules.
