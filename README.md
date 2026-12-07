# Personal-Expense-and-Budget-Analyzer
A Python-based Personal Expense and Budget Analyzer built to help students track daily expenses, manage monthly allowances, set category budgets, and generate automated spending alerts and reports.
class ExpenseAnalyzer:
    def __init__(self):
        self.monthly_budget = 0.0
        self.expenses = []  # List to store expense dictionaries

    def set_budget(self):
        try:
            budget = float(input("Enter your total monthly budget (₹): "))
            if budget < 0:
                print("Budget cannot be negative. Try again.")
                return
            self.monthly_budget = budget
            print(f"✅ Monthly budget successfully set to ₹{self.monthly_budget:.2f}\n")
        except ValueError:
            print("❌ Invalid input. Please enter a valid number.\n")

    def add_expense(self):
        if self.monthly_budget == 0:
            print("⚠️ Please set your monthly budget first!\n")
            return

        print("\n--- Add New Expense ---")
        category = input("Enter category (e.g., Food, Transport, Books, Leisure): ").strip()
        
        try:
            amount = float(input("Enter amount (₹): "))
            if amount <= 0:
                print("❌ Amount must be greater than zero.\n")
                return
        except ValueError:
            print("❌ Invalid amount format. Please enter a number.\n")
            return

        description = input("Enter brief description/notes: ").strip()

        expense = {
            "category": category,
            "amount": amount,
            "description": description
        }
        
        self.expenses.append(expense)
        print(f"✅ Expense of ₹{amount:.2f} added successfully under '{category}'!\n")
        
        # Check if total expenses exceed budget
        self.check_budget_alert()

    def check_budget_alert(self):
        total_spent = sum(item["amount"] for item in self.expenses)
        if total_spent > self.monthly_budget:
            print(f"🚨 ALERT: You have exceeded your monthly budget! Spent: ₹{total_spent:.2f} / Budget: ₹{self.monthly_budget:.2f}\n")
        elif total_spent >= 0.8 * self.monthly_budget:
            print(f"⚠️ WARNING: You have used 80% or more of your monthly budget (Spent: ₹{total_spent:.2f}).\n")

    def view_summary(self):
        print("\n========================================")
        print("          EXPENSE SUMMARY REPORT        ")
        print("========================================")
        print(f"Total Monthly Budget : ₹{self.monthly_budget:.2f}")
        
        total_spent = sum(item["amount"] for item in self.expenses)
        remaining_balance = self.monthly_budget - total_spent
        
        print(f"Total Amount Spent   : ₹{total_spent:.2f}")
        print(f"Remaining Balance    : ₹{remaining_balance:.2f}")
        print("----------------------------------------")

        if not self.expenses:
            print("No expenses recorded yet.")
        else:
            print("\nCategory-wise Breakdown:")
            category_totals = {}
            for item in self.expenses:
                cat = item["category"]
                category_totals[cat] = category_totals.get(cat, 0) + item["amount"]
            
            for cat, amt in category_totals.items():
                percentage = (amt / self.monthly_budget * 100) if self.monthly_budget > 0 else 0
                print(f"  - {cat}: ₹{amt:.2f} ({percentage:.1f}% of budget)")

            print("\nDetailed Transaction History:")
            for idx, item in enumerate(self.expenses, 1):
                print(f"  {idx}. [{item['category']}] ₹{item['amount']:.2f} - {item['description']}")
        print("========================================\n")


def main():
    analyzer = ExpenseAnalyzer()
    
    while True:
        print("=== Personal Expense & Budget Analyzer ===")
        print("1. Set Monthly Budget")
        print("2. Add Expense")
        print("3. View Summary & Reports")
        print("4. Exit")
        
        choice = input("Select an option (1-4): ").strip()
        
        if choice == '1':
            analyzer.set_budget()
        elif choice == '2':
            analyzer.add_expense()
        elif choice == '3':
            analyzer.view_summary()
        elif choice == '4':
            print("Exiting application. Keep tracking your finances!")
            break
        else:
            print("❌ Invalid choice. Please select between 1 and 4.\n")


if __name__ == "__main__":
    main()
