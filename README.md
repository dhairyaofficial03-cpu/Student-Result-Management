# Student-Result-Management

print("STUDENT RESULT MANAGEMENT SYSTEM")

name = input("Enter Student Name: ")
roll = input("Enter Roll Number: ")

sub1 = int(input("Enter marks of Subject 1: "))
sub2 = int(input("Enter marks of Subject 2: "))
sub3 = int(input("Enter marks of Subject 3: "))
sub4 = int(input("Enter marks of Subject 4: "))
sub5 = int(input("Enter marks of Subject 5: "))

total = sub1 + sub2 + sub3 + sub4 + sub5
percentage = total / 5

if percentage >= 90:
    grade = "A+"
elif percentage >= 80:
    grade = "A"
elif percentage >= 70:
    grade = "B"
elif percentage >= 60:
    grade = "C"
elif percentage >= 40:
    grade = "D"
else:
    grade = "F"

print("\nRESULT")
print("Name =", name)
print("Roll Number =", roll)
print("Total Marks =", total)
print("Percentage =", percentage)
print("Grade =", grade)

if percentage >= 40:
    print("Status = Pass")
else:
    print("Status = Fail")
