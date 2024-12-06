## Method Overloading

> Method Overloading is a way of allowing multiple methods with the same name in a class to work through the methods having differing parameters, whether it be a different number of parameters, order of parameters, or data types.

```
class Calculator {
public:
    // Overloaded method for adding two integers
    int add(int a, int b) {
        return a + b;
    }

    // Overloaded method for adding three integers
    int add(int a, int b, int c) {
        return a + b + c;
    }

    // Overloaded method for adding two floating-point numbers
    double add(double a, double b) {
        return a + b;
    }

    // Overloaded method for adding an integer and a floating-point number
    double add(int a, double b) {
        return a + b;
    }

    // Overloaded method for adding a floating-point number and an integer
    double add(double a, int b) {
        return a + b;
    }
};

int main() {
    Calculator calc;

    // Calling different overloaded methods
    std::cout << "Addition of 5 and 10: " << calc.add(5, 10) << std::endl;
    std::cout << "Addition of 1, 2, and 3: " << calc.add(1, 2, 3) << std::endl;
    std::cout << "Addition of 2.5 and 3.1: " << calc.add(2.5, 3.1) << std::endl;
    std::cout << "Addition of 10 and 2.5: " << calc.add(10, 2.5) << std::endl;
    std::cout << "Addition of 2.5 and 10: " << calc.add(2.5, 10) << std::endl;

    return 0;
}
```