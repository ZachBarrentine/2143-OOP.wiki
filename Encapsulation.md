## Encapsulation

> Encapsulation is the process of grouping data and methods together in a way that best protects and organizes them. This can be done through access modifiers such as private, protected, and public within classes. The use of Encapsulation helps secure information in a program.

```
class BankAccount {
private:
    // Private data members
    std::string accountHolderName;
    double balance;

public:
    // Constructor to initialize the account
    BankAccount(const std::string& name, double initialBalance)
        : accountHolderName(name), balance(initialBalance) {}

    // Public method to get the account holder's name
    std::string getAccountHolderName() const {
        return accountHolderName;
    }

    // Public method to get the account balance
    double getBalance() const {
        return balance;
    }

    // Public method to deposit money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            std::cout << "Deposited $" << amount << " successfully." << std::endl;
        } else {
            std::cout << "Deposit amount must be positive." << std::endl;
        }
    }

    // Public method to withdraw money
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            std::cout << "Withdrew $" << amount << " successfully." << std::endl;
        } else {
            std::cout << "Insufficient balance or invalid amount." << std::endl;
        }
    }
};
```