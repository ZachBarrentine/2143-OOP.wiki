## Object-Oriented Design Principles

> Object-Oriented Design Principles are rulesets that help developers to maintain and create efficient, reusable frameworks. These allow for a concise structure and efficient inheritance, encapsulation, abstraction, and other key OOP concepts. Some examples of Object-Oriented Design Principles include the Open-Closed Principle (OCP) and Single Responsibility Principle (SRP).

```
class Employee {
protected:
    std::string name;
    double baseSalary;

public:
    Employee(const std::string& name, double baseSalary) 
        : name(name), baseSalary(baseSalary) {}

    virtual ~Employee() {}

    // Pure virtual function (Polymorphism)
    virtual double calculateSalary() const = 0;

    virtual void displayDetails() const {
        std::cout << "Name: " << name << ", Base Salary: $" << baseSalary;
    }
};

// Derived Class: Full-Time Employee (Inheritance)
class FullTimeEmployee : public Employee {
private:
    double bonus;

public:
    FullTimeEmployee(const std::string& name, double baseSalary, double bonus) 
        : Employee(name, baseSalary), bonus(bonus) {}

    double calculateSalary() const override {
        return baseSalary + bonus;  // Add bonus to base salary
    }

    void displayDetails() const override {
        Employee::displayDetails();
        std::cout << ", Bonus: $" << bonus 
                  << ", Total Salary: $" << calculateSalary() << std::endl;
    }
};

// Derived Class: Part-Time Employee (Inheritance)
class PartTimeEmployee : public Employee {
private:
    int hoursWorked;
    double hourlyRate;

public:
    PartTimeEmployee(const std::string& name, double baseSalary, int hoursWorked, double hourlyRate) 
        : Employee(name, baseSalary), hoursWorked(hoursWorked), hourlyRate(hourlyRate) {}

    double calculateSalary() const override {
        return baseSalary + (hoursWorked * hourlyRate);  // Add hourly earnings to base salary
    }

    void displayDetails() const override {
        Employee::displayDetails();
        std::cout << ", Hours Worked: " << hoursWorked 
                  << ", Hourly Rate: $" << hourlyRate 
                  << ", Total Salary: $" << calculateSalary() << std::endl;
    }
};

// Employee Manager Class (Single Responsibility & Open-Closed Principle)
class EmployeeManager {
private:
    std::vector<std::shared_ptr<Employee>> employees;

public:
    void addEmployee(const std::shared_ptr<Employee>& employee) {
        employees.push_back(employee);  // Store employees in the collection
    }

    void displayAllEmployees() const {
        for (const auto& employee : employees) {
            employee->displayDetails();
        }
    }
};

int main() {
    EmployeeManager manager;

    // Creating employees using polymorphism
    manager.addEmployee(std::make_shared<FullTimeEmployee>("Alice", 50000, 10000));
    manager.addEmployee(std::make_shared<PartTimeEmployee>("Bob", 20000, 100, 20.0));

    // Display details of all employees
    std::cout << "Employee Details:\n";
    manager.displayAllEmployees();

    return 0;
}
```