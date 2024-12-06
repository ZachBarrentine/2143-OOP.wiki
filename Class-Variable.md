## Class Variable

> A Class Variable is a variable declared within the class. A Class Variable can be declared through the **static** keyword which allows for the variable to be shared through all instances of it.

```

class Counter {
private:
    static int count; // Class variable (shared among all objects)

public:
    // Constructor increments the count
    Counter() {
        ++count;
    }

    // Destructor decrements the count
    ~Counter() {
        --count;
    }

    // Static function to get the current count
    static int getCount() {
        return count;
    }
};

// Definition and initialization of the static class variable
int Counter::count = 0;

int main() {
    std::cout << "Initial count: " << Counter::getCount() << std::endl;

    Counter c1;
    Counter c2;

    std::cout << "Count after creating c1 and c2: " << Counter::getCount() << std::endl;

    {
        Counter c3;
        std::cout << "Count after creating c3: " << Counter::getCount() << std::endl;
    } // c3 is destroyed here

    std::cout << "Count after destroying c3: " << Counter::getCount() << std::endl;

    return 0;
}
```