## Static (Methods and Variables)

> Static Methods and Variables are shared among all instances of their respective class. They are used to maximize efficiency in memory allocation as well as to have a standard within a program.

```
class Counter {
private:
    static int count;  // Static variable to track the number of objects created
    int id;            // Unique ID for each object

public:
    // Constructor
    Counter() : id(++count) {
        std::cout << "Counter object with ID " << id << " created.\n";
    }

    // Static method to get the current count
    static int getCount() {
        return count;
    }

    // Method to get the ID of an object
    int getID() const {
        return id;
    }
};

// Define and initialize the static variable
int Counter::count = 0;

int main() {
    std::cout << "Initial count: " << Counter::getCount() << std::endl;

    // Create some Counter objects
    Counter c1, c2, c3;

    // Access static method
    std::cout << "Number of Counter objects created: " << Counter::getCount() << std::endl;

    // Access non-static method
    std::cout << "Object c1 ID: " << c1.getID() << std::endl;
    std::cout << "Object c2 ID: " << c2.getID() << std::endl;

    return 0;
}
```