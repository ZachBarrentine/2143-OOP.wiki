## Instance Variable

> An Instance Variable is a variable that is associated with a specific instance of a class. Additionally, it is defined with the class. This leads to the maintenance of unique states, allowing for variables to be differentiated despite belonging to the same class.

```
class Person {
private:
    // Instance variables (or member variables)
    std::string name;
    int age;

public:
    // Constructor to initialize instance variables
    Person(const std::string& personName, int personAge) : name(personName), age(personAge) {}

    // Getter methods for instance variables
    std::string getName() const {
        return name;
    }

    int getAge() const {
        return age;
    }

    // Method to display information about the person
    void displayInfo() const {
        std::cout << "Name: " << name << ", Age: " << age << std::endl;
    }
};

int main() {
    // Create objects (instances) of the Person class
    Person person1("Alice", 30);
    Person person2("Bob", 25);

    // Access instance variables through methods
    person1.displayInfo();
    person2.displayInfo();

    return 0;
}
```