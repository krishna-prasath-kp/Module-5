# Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student's name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student's name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
```py
name = input()


class Student:
    def __init__(self):
        self.a = name

    def show(self):
        print("This is non-parameterized constructor")
        print("Welcome", self.a)


obj = Student()
obj.show()
```

## Output
Sample run:
```
Krishna
This is non-parameterized constructor
Welcome Krishna
```

## Result
Successfully wrote a Python program that creates a `Student` class with a **default (non-parameterized) constructor**. The constructor stores the name entered by the user, and the `show()` method prints the message along with a welcome to the student.

**Note:** The exact wording of the welcome line (for example, `Welcome Krishna` or `Welcome to the class, Krishna`) may differ in your lab's expected output, so check the sample output in your question before submitting.
