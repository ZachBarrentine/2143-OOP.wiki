## Generics

> Generics are an arrangement for creating classes and/or functions that can handle any type of data. They are typically known for use within languages such as Java and C#. _Runtime polymorphism_ is the priority in which a Generic runs.

## Templates

> Templates are an arrangement for creating functions or classes that can work with any type of data. They are typically known for use within C++. _Compile-time polymorphism_ is the priority in which a Template runs.

```
// Function Template
template <typename T>
T getMax(T a, T b) {
    return (a > b) ? a : b;
}

// Class Template
template <typename T>
class Calculator {
private:
    T a, b;

public:
    // Constructor to initialize values
    Calculator(T x, T y) : a(x), b(y) {}

    // Methods for basic arithmetic
    T add() {
        return a + b;
    }

    T subtract() {
        return a - b;
    }

    T multiply() {
        return a * b;
    }

    T divide() {
        if (b != 0) {
            return a / b;
        } else {
            throw std::runtime_error("Error: Division by zero.");
        }
    }
};

int main() {
    // Using the function template
    std::cout << "Max of 10 and 20: " << getMax(10, 20) << std::endl;
    std::cout << "Max of 3.5 and 2.1: " << getMax(3.5, 2.1) << std::endl;

    // Using the class template
    Calculator<int> intCalc(10, 5);
    std::cout << "\nInteger Calculator:" << std::endl;
    std::cout << "Add: " << intCalc.add() << std::endl;
    std::cout << "Subtract: " << intCalc.subtract() << std::endl;
    std::cout << "Multiply: " << intCalc.multiply() << std::endl;
    std::cout << "Divide: " << intCalc.divide() << std::endl;

    Calculator<double> doubleCalc(10.5, 2.5);
    std::cout << "\nDouble Calculator:" << std::endl;
    std::cout << "Add: " << doubleCalc.add() << std::endl;
    std::cout << "Subtract: " << doubleCalc.subtract() << std::endl;
    std::cout << "Multiply: " << doubleCalc.multiply() << std::endl;
    std::cout << "Divide: " << doubleCalc.divide() << std::endl;

    return 0;
}
```