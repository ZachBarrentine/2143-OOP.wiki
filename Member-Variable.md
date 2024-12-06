## Member Variable

> A Member Variable is a variable defined within a class that can either belong to instances of a class or be shared among all objects of a class. The purpose is to define the scope of a variable within a class. To make a Member Variable a class variable, the _static_ keyword is used.

```

class Car {
private:
    // Instance member variables
    std::string brand;
    int year;
    double price;

public:
    // Constructor to initialize the member variables
    Car(const std::string& carBrand, int carYear, double carPrice) 
        : brand(carBrand), year(carYear), price(carPrice) {}

    // Member function to display the car information
    void displayInfo() const {
        std::cout << "Brand: " << brand << ", Year: " << year << ", Price: $" << price << std::endl;
    }

    // Getter function to access the brand
    std::string getBrand() const {
        return brand;
    }

    // Getter function to access the year
    int getYear() const {
        return year;
    }

    // Getter function to access the price
    double getPrice() const {
        return price;
    }

    // Setter function to update the price
    void setPrice(double newPrice) {
        price = newPrice;
    }
};

int main() {
    // Create an object (instance) of the Car class
    Car car1("Toyota", 2022, 30000.0);

    // Access member variables through member functions
    car1.displayInfo();

    // Modify the price using the setter function
    car1.setPrice(28000.0);
    
    // Display updated information
    std::cout << "Updated ";
    car1.displayInfo();

    return 0;
}
```