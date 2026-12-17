

import csv
import os

FILE_NAME = "expenses.csv"


# Add a new expense
def add_expense():
    desc = input("Enter expense description: ")

    try:
        amount = float(input("Enter expense amount (₹): "))

        if amount <= 0:
            print("Amount must be greater than zero.")
            return

        with open(FILE_NAME, "a", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([desc, amount])

        print("Expense added successfully!")

    except ValueError:
        print("Please enter a valid amount.")


# View all expenses
def view_expenses():
    if not os.path.exists(FILE_NAME):
        print("No expenses found.")
        return

    total = 0

    with open(FILE_NAME, "r", newline="") as file:
        reader = csv.reader(file)

        print("\n------- Expense List -------")

        found = False

        for row in reader:
            if len(row) == 2:
                print(f"Item: {row[0]} | Amount: ₹{float(row[1]):.2f}")
                total += float(row[1])
                found = True

        if not found:
            print("No expenses recorded.")

        print("----------------------------")
        print(f"Total Expenses: ₹{total:.2f}")


# Calculate total expenses
def total_expenses():
    total = 0

    if not os.path.exists(FILE_NAME):
        print("Total Expenses: ₹0.00")
        return

    with open(FILE_NAME, "r", newline="") as file:
        reader = csv.reader(file)

        for row in reader:
            if len(row) == 2:
                total += float(row[1])

    print(f"Total Expenses: ₹{total:.2f}")


# Main application
def main():
    while True:
        print("\n===== EXPENSE TRACKER =====")
        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Total Expenses")
        print("4. Exit")

        choice = input("Enter your choice (1-4): ")

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            total_expenses()

        elif choice == "4":
            print("Thank you for using Expense Tracker!")
            break

        else:
            print("Invalid choice. Please try again.")


if __name__ == "__main__":
    main()








