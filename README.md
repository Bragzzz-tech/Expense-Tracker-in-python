# Expense-Tracker-in-python

import csv
from datetime import datetime
from collections import defaultdict

# Store expenses as dictionaries
expenses = []


def add_expense():
    print("\n--- Add Expense ---")

    # Validate date
    while True:
        date = input("Enter date (YYYY-MM-DD): ")

        try:
            datetime.strptime(date, "%Y-%m-%d")
            break
        except ValueError:
            print("Invalid date! Use YYYY-MM-DD format.")

    # Get category
    category = input("Enter category: ").strip()

    if not category:
        print("Category cannot be empty!")
        return

    # Validate amount
    while True:
        try:
            amount = float(input("Enter amount: "))

            if amount <= 0:
                print("Amount must be greater than zero!")
            else:
                break

        except ValueError:
            print("Enter a valid number!")

    # Store as dictionary
    expense = {
        "date": date,
        "category": category,
        "amount": amount
    }

    expenses.append(expense)

    print("Expense added successfully!")


def category_totals():
    totals = defaultdict(float)

    for expense in expenses:
        totals[expense["category"]] += expense["amount"]

    print("\n--- Category-wise Spending ---")

    for category, total in totals.items():
        print(f"{category}: Rs. {total:.2f}")


def save_to_csv():
    with open("expenses.csv", "w", newline="") as file:

        fieldnames = ["date", "category", "amount"]

        writer = csv.DictWriter(file, fieldnames=fieldnames)

        writer.writeheader()
        writer.writerows(expenses)

    print("\nExpenses saved to expenses.csv!")


def main():
    while True:
        print("\n===== EXPENSE TRACKER =====")
        print("1. Add Expense")
        print("2. View Category Totals")
        print("3. Save to CSV")
        print("4. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_expense()

        elif choice == "2":
            category_totals()

        elif choice == "3":
            save_to_csv()

        elif choice == "4":
            save_to_csv()
            print("Thank you for using Expense Tracker!")
            break

        else:
            print("Invalid choice! Try again.")


if __name__ == "__main__":
    main()
