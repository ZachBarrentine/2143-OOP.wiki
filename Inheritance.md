## Inheritance

> Inheritance is a form of relation between two classes. Typically defined as a _"is-a"_ relationship. This class relationship is often used when regarding bestowing traits from a parent class to a child class.

```
class Animal {
protected:
    std::string name;

public:
    // Constructor
    Animal(const std::string& animalName) : name(animalName) {}

    // Virtual function to make it possible to override in derived classes
    virtual void sound() const {
        std::cout << name << " makes a sound." << std::endl;
    }

    // Getter for name
    std::string getName() const {
        return name;
    }
};

// Derived class
class Dog : public Animal {
public:
    // Constructor that calls the base class constructor
    Dog(const std::string& dogName) : Animal(dogName) {}

    // Overriding the sound function for Dog
    void sound() const override {
        std::cout << name << " barks." << std::endl;
    }
};

// Another derived class
class Cat : public Animal {
public:
    // Constructor that calls the base class constructor
    Cat(const std::string& catName) : Animal(catName) {}

    // Overriding the sound function for Cat
    void sound() const override {
        std::cout << name << " meows." << std::endl;
    }
};

int main() {
    // Creating objects of derived classes
    Dog dog("Buddy");
    Cat cat("Whiskers");

    // Using base class pointers to call the derived class methods
    Animal* animalPtr;

    animalPtr = &dog;
    animalPtr->sound();  // Calls Dog's version of sound()

    animalPtr = &cat;
    animalPtr->sound();  // Calls Cat's version of sound()

    return 0;
}
```