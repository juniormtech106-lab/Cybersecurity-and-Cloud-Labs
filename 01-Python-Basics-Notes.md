# Python Programming Foundations (Lessons 1 to 3)

Study notes from WeThinkCode_ CodeQuest (December 2026).

## Lesson 1: Flowcharts, Pseudocode & Output
* **Flowchart:** A visual map of a program using shapes (Ovals = Start/Stop, Parallelogram = Input/Output, Rectangle = Process, Diamond = Decision).
* **Pseudocode:** Basically the first draft before the final code (`BEGIN ... END`). It lets me plan the logic in plain English before worrying about strict Python punctuation, and the same plan can be used for other languages like Java later.
* **Python Output:** `print()` displays text on the screen.

```python
print("Sawubona, Mntase!")
```

## Lesson 2: Variables
* **Variable:** Like a labelled box in memory that holds a value (e.g., `name = "Junior"`).
* **Flowchart Rule:** Storing data in a variable goes inside a Process rectangle (behind-the-scenes work), while showing it on screen goes inside an Input/Output parallelogram.
* **Mistake to avoid:** Putting quotes around a variable name (`print("name")`) prints the literal word "name". Leaving quotes out (`print(name)`) opens the box and prints `Junior`.

## Lesson 3: User Input
* `input()` asks the user a question and pauses until they type an answer.
* Saving that input into a variable (`colour = input("What is your favourite colour? ")`) lets me print whatever they typed later using `print(colour)`.
* **Lesson learned:** Python is strict about spelling—mixing up `colour` and `color` causes a `NameError`.

## Side Notes: Rules for `if`, `elif`, and `else`
* Use `=` to store a value (`road = "right"`), and double `==` to ask a question (`if road == "right":`).
* Always put a colon `:` at the end of `if`, `elif`, and `else` lines.
* Indent 4 spaces underneath so Python knows which lines belong inside that choice.
