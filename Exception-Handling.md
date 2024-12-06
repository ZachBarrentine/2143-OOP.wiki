## Exception Handling

> Exception Handling is a "back door" solution to possible errors or oversights in a program. It allows for a safe alternative path or exit from a program if something in the program goes wrong. Examples of this would be cerr messages as well as force quitting a program.

```
// Function that performs division and throws an exception if divisor is zero
double divide(double numerator, double denominator) {
    if (denominator == 0) {
        throw std::invalid_argument("Error: Division by zero is not allowed.");
    }
    return numerator / denominator;
}

int main() {
    double num, denom, result;

    try {
        std::cout << "Enter numerator: ";
        std::cin >> num;

        std::cout << "Enter denominator: ";
        std::cin >> denom;

        // Attempt division
        result = divide(num, denom);
        std::cout << "Result: " << result << std::endl;
    } catch (const std::invalid_argument& e) {
        // Handle division by zero exception
        std::cerr << e.what() << std::endl;
    } catch (...) {
        // Catch any other exceptions
        std::cerr << "An unknown error occurred." << std::endl;
    }

    std::cout << "Program continues after exception handling." << std::endl;

    return 0;
}
```