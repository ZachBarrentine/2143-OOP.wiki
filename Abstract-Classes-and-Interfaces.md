## Abstract Classes

> An Abstract Class is a class that is implemented with the intention of being overridden in one or more derived classes. Due to this, it cannot be instantiated on its own. It often contains at least one pure virtual function.


## Interfaces

> An Interface is a type of Abstract Class that contains only pure virtual function(s). This is done if a programmer wishes for the Abstract Class to perform as a basis for other classes that will utilize it and override it.

```
class Shape {
public:
    virtual void draw() const = 0;   // Pure virtual function
    virtual double area() const = 0; // Pure virtual function
    virtual ~Shape() = default;     // Virtual destructor for proper cleanup
};

// Concrete class for Circle
class Circle : public Shape {
private:
    double radius;
public:
    Circle(double r) : radius(r) {}

    void draw() const override {
        std::cout << "Drawing a Circle with radius " << radius << std::endl;
    }

    double area() const override {
        return 3.14159 * radius * radius;
    }
};

// Concrete class for Rectangle
class Rectangle : public Shape {
private:
    double width, height;
public:
    Rectangle(double w, double h) : width(w), height(h) {}

    void draw() const override {
        std::cout << "Drawing a Rectangle with width " << width << " and height " << height << std::endl;
    }

    double area() const override {
        return width * height;
    }
};

int main() {
    std::vector<std::unique_ptr<Shape>> shapes;

    shapes.emplace_back(std::make_unique<Circle>(5.0));
    shapes.emplace_back(std::make_unique<Rectangle>(4.0, 6.0));

    for (const auto& shape : shapes) {
        shape->draw();
        std::cout << "Area: " << shape->area() << std::endl;
    }

    return 0;
}
```