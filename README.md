## Krishna Prasath P (26017238)

# 1. Constructors in Python: Welcome Message with Student Name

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
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that creates a `Student` class with a **default (non-parameterized) constructor** and displays a welcome message with the student's name.


# 2. Destructor in Python

## 🎯 Aim
To write a Python program that demonstrates a **destructor** using a simple class `Demo`.

## 🧠 Algorithm
1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.

## 🧾 Program
```py
class Demo:
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    def __del__(self):
        print("Object is being destroyed")


obj = Demo()
del obj
```

## 🧪 Output
```
Alive
Object is being destroyed
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses a **constructor** (`__init__`) and a **destructor** (`__del__`). The `del obj` statement removes the last reference to the object, so `__del__` is called.


# 3. Hierarchical Inheritance in Python

## 🎯 Aim
To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description
- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`
- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`
- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm
1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## 🧾 Program
```py
class Details:
    def getName(self):
        self.name = input("Enter name: ")

    def getAge(self):
        self.age = int(input("Enter age: "))


class Employee(Details):
    def getEmployeeDetails(self):
        self.getName()
        self.getAge()
        self.employee_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")

    def showEmployeeDetails(self):
        print("\n--- Employee Details ---")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.employee_id)
        print("Department:", self.department)


class Patient(Details):
    def getPatientDetails(self):
        self.getName()
        self.getAge()
        self.patient_id = input("Enter patient ID: ")
        self.disease = input("Enter disease: ")

    def showPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Patient ID:", self.patient_id)
        print("Disease:", self.disease)


print("Enter Employee Details")
emp = Employee()
emp.getEmployeeDetails()

print("\nEnter Patient Details")
pat = Patient()
pat.getPatientDetails()

emp.showEmployeeDetails()
pat.showPatientDetails()
```

## Sample Output
```
Enter Employee Details
Enter name: Arun
Enter age: 30
Enter employee ID: E101
Enter department: IT

Enter Patient Details
Enter name: Meena
Enter age: 45
Enter patient ID: P202
Enter disease: Fever

--- Employee Details ---
Name: Arun
Age: 30
Employee ID: E101
Department: IT

--- Patient Details ---
Name: Meena
Age: 45
Patient ID: P202
Disease: Fever
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that demonstrates **Hierarchical Inheritance**, where `Employee` and `Patient` both inherit from the same base class `Details`.


# 4. Multilevel Inheritance Example in Python

## 🎯 Aim
To write a Python program that uses multilevel inheritance to get and display a person's name, age, and location.

## 🧠 Algorithm
1. **Parent Class**
   - `__init__(name)` initializes the `name` attribute.
   - `getName()` returns the `name`.
2. **Child Class (inherits Parent)**
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.
   - `getAge()` returns the `age`.
3. **Grandchild Class (inherits Child)**
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.
   - `getLocation()` returns the `location`.
4. **Input & Output**
   - Take user input for name, age, and location.
   - Create an instance of `Grandchild`.
   - Print all details using class methods.

## 🧾 Program
```py
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

person = Grandchild(name, age, location)

print("Name:", person.getName())
print("Age:", person.getAge())
print("Location:", person.getLocation())
```

## Sample Output
```
Enter name: Arun
Enter age: 21
Enter location: Madurai
Name: Arun
Age: 21
Location: Madurai
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that demonstrates **Multilevel Inheritance**, where `Grandchild` inherits from `Child`, which inherits from `Parent`.


# 5. Arithmetic Operations Using Multiple Inheritance in Python

## 🎯 Aim
To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm
1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program
```py
class Calculation1:
    def Summation(self, a, b):
        return a + b


class Calculation2:
    def Subtraction(self, a, b):
        return a - b


class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        return a / b


a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

obj = Derived()

print("Sum:", obj.Summation(a, b))
print("Difference:", obj.Subtraction(a, b))
print("Division:", obj.Division(a, b))
```

## Output Example
```
Enter first number: 20
Enter second number: 5
Sum: 25
Difference: 15
Division: 4.0
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that demonstrates **Multiple Inheritance**, where the `Derived` class inherits from both `Calculation1` and `Calculation2` and adds its own `Division()` method.
