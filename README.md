Name: Ansh Raj
Course: BCA(AI & DS )
Roll No.: 2501060133
Sr No.: 54
Subject: Python
Assignment No.: 5

PROGRAM : MULTILEVEL INHERITANCE IN PYTHON
-----------------------------------------

Aim:
To design a Python program using multilevel inheritance
(Person → Student → Exam) to compute and display total marks.

Theory:
Multilevel inheritance is a type of inheritance where a class
inherits from a derived class, making a chain of inheritance.
In this program, the Exam class inherits properties from Student,
which further inherits from the Person class.

Program Code:

class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def display_person(self):
        print("Name:", self.name)
        print("Age:", self.age)


class Student(Person):
    def __init__(self, name, age, course):
        super().__init__(name, age)
        self.course = course

    def display_student(self):
        print("Course:", self.course)


class Exam(Student):
    def __init__(self, name, age, course, m1, m2, m3):
        super().__init__(name, age, course)
        self.m1 = m1
        self.m2 = m2
        self.m3 = m3

    def calculate_total(self):
        return self.m1 + self.m2 + self.m3

    def display_details(self):
        self.display_person()
        self.display_student()
        print("Marks in Subject 1:", self.m1)
        print("Marks in Subject 2:", self.m2)
        print("Marks in Subject 3:", self.m3)
        print("Total Marks:", self.calculate_total())


 Object creation
e1 = Exam("Ansh", 18, "B.Tech CSE", 85, 78, 90)

Display complete details
e1.display_details()


Output:
Name: Ansh
Age: 18
Course: B.Tech CSE
Marks in Subject 1: 85
Marks in Subject 2: 78
Marks in Subject 3: 90
Total Marks: 253

Conclusion:
This program demonstrates multilevel inheritance in Python where
the Exam class inherits data and methods from the Student and Person
classes, allowing reuse of code and structured representation of data.
