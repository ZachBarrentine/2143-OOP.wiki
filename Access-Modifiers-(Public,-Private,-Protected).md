## Access Modifiers

> Access Modifiers are keywords that determine the accessibility of certain values in a program. There are 3 major types of access modifiers: Public, Private, and Protected.

### Public

> A data member type that can be accessed anywhere in a program

### Private

> A data member type that can be accessed _only_ within the class from which it is created.

### Protected

> A data member type that can be accessed within the class from which it is created as well as through derived classes.

```
class Base {
private:
    int privateVar; // Only accessible within the class
protected:
    int protectedVar; // Accessible within the class and derived classes
public:
    int publicVar; // Accessible from anywhere

    // Constructor to initialize variables
    Base(int priv, int prot, int pub)
        : privateVar(priv), protectedVar(prot), publicVar(pub) {}

    // Public member function to access privateVar
    int getPrivateVar() const {
        return privateVar;
    }
};

// Derived class
class Derived : public Base {
public:
    // Constructor that forwards initialization to the Base class
    Derived(int priv, int prot, int pub)
        : Base(priv, prot, pub) {}

    // Public method that can access protectedVar from the base class
    void accessProtectedVar() {
        std::cout << "Accessing protectedVar: " << protectedVar << std::endl;
    }
};

int main() {
    Base base(10, 20, 30);

    // Access public variable directly
    std::cout << "Public Variable: " << base.publicVar << std::endl;

    // Access private variable using a public member function
    std::cout << "Private Variable (via getter): " << base.getPrivateVar() << std::endl;

    Derived derived(40, 50, 60);

    // Access publicVar from the derived object
    std::cout << "Derived Public Variable: " << derived.publicVar << std::endl;

    // Access protectedVar using a derived class method
    derived.accessProtectedVar();

    // Uncommenting the following lines will cause compilation errors:
    // base.privateVar = 15; // Error: privateVar is private
    // derived.protectedVar = 25; // Error: protectedVar is protected

    return 0;
}
```