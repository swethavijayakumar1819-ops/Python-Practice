#Question 1
students = ["Hafil", "Vinitha", "Deepshika", "Swetha", "Akshaya"]

try:
    index = int(input("Enter index number: "))
    print("Student Name:", students[index])

except ValueError:
    print("Invalid input! Please enter a number.")

except IndexError:
    print("Invalid index! Please enter between 0 and 4.")



#Question 1
name = input("Enter student name: ")
age = input("Enter student age: ")
course = input("Enter course: ")

file = open("student.txt", "w")

file.write("Student Name: " + name + "\n")
file.write("Age: " + age + "\n")
file.write("Course: " + course + "\n")

file.close()

file = open("student.txt", "r")

print("\nStudent Details:")
print(file.read())


#Question 2
file = open("notes.txt", "w")

file.write("Python is a programming language.\n")
file.write("Python is easy to learn.\n")
file.write("File handling is useful.\n")
file.write("We can read and write files.\n")
file.write("Python supports exception handling.\n")

file.close()

file = open("notes.txt", "r")

print("File Contents:")
print(file.read())

file.close()

file = open("notes.txt", "r")

lines = file.readlines()

print("Total Number of Lines:", len(lines))

file.close()

file.close()
