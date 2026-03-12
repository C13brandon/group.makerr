# group.makerr

import random

original_students = [
    "Brian", "Brianna", "Carlos", "Daniel", "Emma",
    "Fatima", "Gabriel", "Hannah", "Isaiah", "Jasmine",
    "Kevin", "Lily", "Marcus", "Noah", "Olivia",
    "Priya", "Ryan", "Sofia", "Tyler", "Zoe"
]

exceptions = []

answer = input("Do you want to enter exceptions? (yes/no): ").lower()

if answer == "yes":
    print("Enter names of two students who CANNOT be together.")
    print("Type 'done' when finished.")

    while True:
        student1 = input("First student name: ")

        if student1.lower() == "done":
            break

        if student1 not in original_students:
            print("Error: That student is not in the list. Please try again.")
            continue

        student2 = input("Second student name: ")

        if student2 not in original_students:
            print("Error: That student is not in the list. Please try again.")
            continue

        exceptions.append((student1, student2))


while True:

    group_size = int(input("\nHow many students per group? "))

    while True:
        students = original_students.copy()
        random.shuffle(students)
        groups = []

        for i in range(0, len(students), group_size):
            groups.append(students[i:i+group_size])

        valid = True
        for group in groups:
            for s1, s2 in exceptions:
                if s1 in group and s2 in group:
                    valid = False
                    break
            if not valid:
                break

        if valid:
            break

    print("\nFinal Groups:")
    for i, group in enumerate(groups, start=1):
        print(f"Group {i}: {group}")

    again = input("\nDo you want to create another grouping? (yes/no): ").lower()
    if again != "yes":
        print("Program ended.")
        break
