## Virtual

> The Virtual keyword is used to allow methods to be overridden by a child class while having their own distinct behavior within the current class. In cases where a developer fully intends for a method to be overridden and does not wish for the method to have a behavior in its base class, a pure virtual method can be used. Some perks that come from using the Virtual keyword are an organized structure, such as a roadmap for how classes will interact and inherit, and an allowance for code reusability, both of which can help the programmer in the long term.

```
class Animal {
public:
    // Virtual method to be overridden by derived classes
    virtual void speak() const {
        std::cout << "Animal makes a sound.\n";
    }

    // Non-virtual method
    void eat() const {
        std::cout << "Animal is eating.\n";
    }

    // Virtual destructor
    virtual ~Animal() {
        std::cout << "Animal destructor called.\n";
    }
};

// Derived class: Dog
class Dog : public Animal {
public:
    void speak() const override { // Override the base class method
        std::cout << "Dog barks: Woof woof!\n";
    }

    ~Dog() {
        std::cout << "Dog destructor called.\n";
    }
};

// Derived class: Cat
class Cat : public Animal {
public:
    void speak() const override { // Override the base class method
        std::cout << "Cat meows: Meow meow!\n";
    }

    ~Cat() {
        std::cout << "Cat destructor called.\n";
    }
};
```